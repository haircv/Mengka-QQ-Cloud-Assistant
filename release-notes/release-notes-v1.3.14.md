# QQ云助手 v1.3.14

## 更新内容

- **适配萌卡 3.6.7 → 3.8.4 更新核查**：逐项核对协议升级/回退（Android 9.3.95、Linux 3.2.32）、`get_red_packet_info`（3.7.3 兼容数字字符串、3.8.4 未拆封时省略统计字段）、`get_farm_friends` 暂停维护与 `get_qq_classic_farm_code` 恢复等变更。插件不硬编码协议 ID/等级门槛，继续使用 `get_qq_classic_farm_code`，旧版审批接口保持兼容，现有调用无需修改；补充 `get_red_packet_info` 新旧返回格式（字符串数值、省略统计字段）兼容测试。
- **接入萌卡 3.8.4 新增申请/邀请处理接口（清单 action 69 → 76，指令 425 → 435）**：
  - 新增 `set_group_invite`、`set_group_apply`、`set_friend_apply`、`set_filtered_friend_apply`、`set_friend_request`、`get_friend_requests`、`get_filtered_friend_notifications`。
  - 新增指令类目「申请处理」共 10 条（全部 Lv5 主人权限、支持私聊，按节点能力自动注册）：
    - 群通知：`查看群系统通知`、`查看过滤群系统通知`、`处理群系统通知 <序号> <同意|拒绝|拒绝拉黑|忽略> [理由]`、`处理过滤群系统通知 ...`（自动区分群邀请/入群申请，分别调用 `set_group_invite` 或 `set_group_apply`，支持 `reason`/`block`/`filtered`）。
    - 好友通知：`查看好友系统通知`、`处理好友系统通知 <序号> <同意|拒绝|拒绝拉黑> [备注]`（`set_friend_apply`，原样回传字符串 `request_id`、`msg_type`、`request_type`、来源字段与 `action_info`）。
    - 过滤好友通知：`查看过滤好友通知`、`处理过滤好友通知 <序号> <同意|忽略>`（`set_filtered_friend_apply`）。
    - 好友申请：`查看好友申请`、`处理好友申请 <序号> <同意|拒绝|拒绝拉黑> [备注]`（`get_friend_requests` + `set_friend_request`，Android/Linux 通用）。
  - 列表按账号缓存 5 分钟，按序号处理成功后自动清除；未查看、过期、越界均有明确提示。
  - 控制台「群管理 → 申请处理」新增模块（10 个同名操作入口）；控制台模块 **61 → 62**，清单 action **69 → 76**，指令 **425 → 435**。

## 升级说明

- 已安装 1.3.13 及更早版本可在线更新或手动导入 1.3.14。
- 已有数据目录的配置、卡密、权限级别、红包账本、农场/加速设置、点歌线路与指令模板均保留。
- 处理类指令依赖萌卡 3.8.4 新增接口；旧版框架自动不注册对应指令。好友系统通知/过滤好友通知依赖 Android 协议，群系统通知与好友申请列表支持 Android/Linux。
- 控制台为纯静态构建产物，更新后若浏览器缓存旧页面，请强制刷新一次（Ctrl+F5）。
