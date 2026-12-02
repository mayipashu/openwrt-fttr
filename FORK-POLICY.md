# 本 fork 的分支策略

**本仓库跟随上游，并在其上叠加本地修复。**

> 历史说明：2026-11-28 ~ 2026-12-03 期间本仓库曾冻结上游（不 merge），
> 理由是上游一直没修两个光口问题。但冻结导致错过了上游 19 个新功能
> （FTTR 下行口数量可配置、下行桥接统一管理、ACS/CWMP 会话复用、
> OMCI、NPU 流计数器上报等）。2026-12-03 起改为**跟随上游 + 本地补丁**，
> 并保留构建期特征断言，防止 merge 时把光口修复弄丢。

## 曾冻结的原因（这三条上游至今仍未修，仍是我们的本地补丁）

1. `fttr/src/src/platform/h3c_hm2004_du/fmcs.rs` → `update_gpon_control()`
   对本函数不拥有的位做严格读回比较。FMCS FPGA 在下行 PON 引擎运行期间
   会自置该寄存器 `0x01000004` 的其它位，于是出现

   ```
   GPON control readback mismatch: wanted 0x00000002, got 0x00000003
   ```

   调用方据此 `fail_closed()`：关发射、状态钉死在 `OpticalState::Unknown`。

2. `fttr/src/src/controller/optical_owner.rs` → `reconcile()`
   把**周期性轮询**（每秒一次）的失败也送进 `fail_closed()`。
   任何一次 SPI 抖动都会关掉下行光，而 `Unknown` 没有自动恢复路径，
   只能人工 `fttrctl optical reload`。表现是开机一段时间后 FTTR 从机全掉。

3. `fttr/src/src/platform/h3c_hm2004_du/calibration.rs` → `poll_runtime()`
   温度补偿任一次瞬时失败就把 `hardware_applied` 置 false，导致光参数
   （温度/电压/偏置/发送功率）整体消失、补偿永久停摆，只能重启恢复。

这三条由本仓库的本地提交承载，**merge 上游后必须仍在**。

## 分支

| 分支 | 用途 |
|---|---|
| `hm2004-stable` | **默认分支，构建只用这个。** 上游 `main` + 本地光口修复 |
| `main` | 与 `hm2004-stable` 同步，兜底 |

## 同步上游的做法

```sh
git fetch upstream main          # upstream = https://github.com/LazuliKao/openwrt-fttr
git merge upstream/main
# 已知冲突点：fttr/src/src/platform/h3c_hm2004_du/runtime.rs
#   本地：RecoveryBackoff（OpticalState::Unknown 指数退避恢复）
#   上游：use ...openwrt::network; + is_downstream_port()
#   → 两者都要保留，删掉本地已被上游取代的 fn setup_bridge() 包装
cd fttr/src && cargo check --lib   # 必须过
```

> `runtime.rs` 是唯一反复冲突的文件。上游把 `setup_bridge()`（无参包装）
> 重构为 `network::setup_bridge()` + `network::start(..., is_downstream_port)`，
> 所以本地那个包装要删、`use ...openwrt::network;` 要留。

## 改代码 / merge 的安全网

构建仓库 `mayipashu/Actions-PONWRT-HM2004` 的 `diy-part1.sh` 会在编译前
断言这三个特征字符串，缺任一直接 `::error` 停下，不会产出「看起来正常
但下行光会黑」的固件：

- `GPON_CONTROL_READBACK_ATTEMPTS`（写后有界重试）
- `let owned = GPON_TX | GPON_FEC`（只比较自有位）
- `a_poll_failure_keeps_the_line_up`（轮询失败不关光口的测试名）

改 `fmcs.rs` / `optical_owner.rs` / `calibration.rs` 时不要让它们消失。

## 第三方依赖

`rumqttd` 指向 `github.com/mayipashu/rumqtt.git`（见 `fttr/src/Cargo.toml`）。
merge 上游时若上游改了 `Cargo.toml` 的这一行，需要改回自己的 fork，
否则会重新指向 `LazuliKao/rumqtt`。

## 相关仓库

- `mayipashu/luci-app-fttr@package` —— 前端界面包，**直接镜像上游生成的
  `package` 分支**（本地无改动），同步见该仓库 `FORK-POLICY.md`
- `mayipashu/rumqtt@main` —— fttrd 的 MQTT 依赖
