# mimotion

![ 刷步数](https://github.com/TonyJiangWJ/mimotion/actions/workflows/run.yml/badge.svg)
[![GitHub forks](https://img.shields.io/github/forks/TonyJiangWJ/mimotion?style=flat-square)](https://github.com/TonyJiangWJ/mimotion/forks)
[![GitHub stars](https://img.shields.io/github/stars/TonyJiangWJ/mimotion?style=flat-square)](https://github.com/TonyJiangWJ/mimotion/stargazers)
[![GitHub issues](https://img.shields.io/github/issues/TonyJiangWJ/mimotion?style=flat-square)](https://github.com/TonyJiangWJ/mimotion/issues)


## 小米运动自动刷步数（支持邮箱登录）

- 小米运动自动刷步数，小米运动APP现已改名 `Zepp Life`，为方便说明，后面还是称其为小米运动。但下载注册时请搜索 `Zepp Life`。
- 注册账号后建议先去以下网站测试自己的账号刷步数是否正常（注意这些网站只是网络上收集的，不保证安全和有效性）：
  - https://steps.hubp.de/ 提示密码错误时可以多试几次 或者切换网络
  - https://bs.yanwan.store/run4/ 验证码001或998
- 如无法刷步数同步到支付宝等，建议重新注册一个新的。

### 如果觉得好用，请给一个免费的[star](https://github.com/TonyJiangWJ/mimotion/)吧

## Github Actions 部署指南

### 一、Fork 此仓库，然后创建token

#### 创建小权限的限时token，推荐

- 前往[https://github.com/settings/tokens?type=beta](https://github.com/settings/tokens?type=beta)创建个人token，建议使用Fine-grained tokens，避免token泄露导致不必要的麻烦。
- 填写token的名称，用于自己区别干嘛用的。
- 选择token有效期，最大时长为1年。一年后需要重新续期或重建，唯一缺点
- `Repository access` 选择 `Only select repositories` 勾选自己fork后的仓库，下拉可搜索：输入 mimotion 进行检索
- 点击 `Repository permissions` 展开菜单，并勾选以下四个权限即可，其他的可以不勾选
  - `Actions` Access: `Read and write` 用于获取Actions的权限
  - `Contents` Access: `Read and write` 用于更新定时任务和日志文件的权限
  - `Metadata` Access: `Read-only` 这个自带的必选
  - `Workflows` Access: `Read and write` 获取用于更新 `.github/workflow` 下文件的权限

#### 你也可以创建更大权限的不限时token

- 建议使用上面的小权限token，这个token无法指定某一个仓库的权限，也就是token一旦泄露将有可能导致其他人直接自由访问和修改你的所有仓库代码
- 前往[https://github.com/settings/tokens/new](https://github.com/settings/tokens/new)创建
- 填写token名称，选择有效期
- `Select scopes` 勾选 `repo` 和 `workflow` 即可

#### 创建完毕后点击最底下的 `Generate token` 即可生成token，复制token并自己保存一下以备后续使用，关闭当前页面后将无法再看到它。

### 二、设置账号密码

#### 前往仓库设置创建变量

- Settings-->Secrets and variables-->Actions-->New repository secret
- 快捷跳转地址 [https://github.com/${你的github用户名}/mimotion/settings/secrets/actions](../../settings/secrets/actions)
- 点击右侧的 `New repository secret` 即可添加Secret

#### 添加名为 **PAT** 的Secret变量，值为第一步申请的token

- `PAT` 的作用是拿来更新随机执行时间以及加密token数据的，为了保证正常使用，一定要配置正确。

#### 添加名为 **AES_KEY** 的Secret变量，请自行创建一个长度为16个字符的字符串作为密钥

- 注意：密钥不要用中文，长度一定要是16个字符，否则可能出错。
- 如果你有多个账号，或者希望程序自动保存登录信息，就需要设置这个 `AES_KEY`。设置之后，程序会用这个密钥把各个账号的登录token信息加密保存起来。**请一定保管好你的密钥，不要泄露。**
- 同时，请确保你已经正确配置了 PAT 密钥，否则程序无法自动保存和提交信息到仓库。
- 第一次配置 `AES_KEY` 后，运行时可能会看到提示：“密钥不正确或者加密内容损坏 放弃token”，**这是正常现象**。因为原来加密文件用的是我的密钥，和你设置的不同，所以会提示不匹配。你直接忽略它，等程序运行完后，就会用你的新密钥生成一份新的加密文件，下次运行就正常了。
- 配置 `AES_KEY` 后，每个人的仓库里面到会保存一份 `encrypted_tokens.data`。每次更新代码时，这个文件会被覆盖。**为了避免丢失你保存的信息，请在更新代码前备份这个文件**，等代码更新完，再把它放回仓库并提交，最后重新运行workflow。

#### 添加名为 **CONFIG** 的Secret变量

- 需要注意Secret变量是密文，提交后无法查看，只能删除或用新值更新，建议本地保存一下自己的配置数据方便后期修改。
- CONFIG的内容：

  ```json
  {
    "USER": "abcxxx@xx.com",
    "PWD": "password",
    "MIN_STEP": "18000",
    "MAX_STEP": "25000",
    "FULL_STEP_HOUR": "22",
    "PUSH_PLUS_TOKEN": "",
    "PUSH_PLUS_HOUR": "",
    "PUSH_PLUS_MAX": "30",
    "SLEEP_GAP": "5",
    "USE_CONCURRENT": "False"
  }
  ```

  | 字段名             | 格式                                                                                              |
  |-----------------|-------------------------------------------------------------------------------------------------|
  | USER            | 小米运动登录账号，仅支持小米运动账号对应的手机号或邮箱，不支持小米账号                                                             |
  | PWD             | 小米运动登录密码，仅支持小米运动账号对应的密码                                                                         |
  | MIN_STEP        | 最小步数                                                                                            |
  | MAX_STEP        | 最大步数，最大步数和最小步数随机范围随着时间线性增加，在 `FULL_STEP_HOUR` 达到最大值（默认 22 点）                                    |
  | FULL_STEP_HOUR  | 步数达到最大值的北京时间小时数，取值 1~24，默认 22。例如设为 8，则北京时间 8 点起每次执行都是 `MAX_STEP` 步；不填则维持原来的 22 点规则             |
  | PUSH_PLUS_TOKEN | 推送加的个人token,申请地址[pushplus](https://www.pushplus.plus/push1.html)，工作流执行完成后推送每个账号的执行状态信息，如没有则不要填写 |
  | PUSH_PLUS_HOUR  | 限制只在某个整点进行pushplus的推送，值为整数，比如设置21，则只在北京时间21点XX分执行时才进行pushplus的消息推送。如不设置或值非数字则每次执行后都会进行推送        |
  | PUSH_PLUS_MAX   | 设置pushplus最大推送账号详情数，默认为30，超过30个账号将只推送概要信息：多少个成功多少个失败。因为数量太多会导致内容过长无法推送。具体最大值请自行调试               |
  | SLEEP_GAP       | 多账号执行间隔，单位秒，如果账号比较多可以设置的短一点，默认为5秒                                                               |
  | USE_CONCURRENT  | 是否使用多线程，实验性功能，未测试是否有效。账号多的可以试试，将它设置为True即可，启用后 `SLEEP_GAP` 将不再生效                                |

### 三、多账户设置(如用不上请忽略)

- 多账户请用 **#** 分割 然后保存到变量 **USER** 和 **PWD**
- 理论上账户数量不受限制，但是实际要看github actions的资源和华米接口是否有限制，pushplus消息内容应该也有最大长度限制，反正具体上限请自行测试

#### 例如

```json
{
  "USER": "13800138000#13800138001",
  "PWD": "abc123qwe#abcqwe2",
  "MIN_STEP": "18000",
  "MAX_STEP": "25000",
  "PUSH_PLUS_TOKEN": "",
  "PUSH_PLUS_HOUR": ""
}
```

#### 注意 **#** 分隔的账号和密码数量必须匹配，否则将跳过执行

### 四、自定义启动时间（cron-job.org 北京时间定时）

GitHub Actions 自带的 `schedule` **只支持 UTC**，并且 0 点前后是执行高峰，经常排队延迟一两个小时，无法可靠地按北京时间运行。现在改为用免费的 [cron-job.org](https://cron-job.org/) 直接调用 GitHub API 触发工作流，时区选 `Asia/Shanghai`，填的就是北京时间。

#### 1、GitHub 端准备

- 确认 fork 仓库的 Actions 已启用（见第五节），并且 `run.yml` 已在默认分支上（本项目已把 `schedule` 移除，只保留 `workflow_dispatch`）。
- 单独创建一个 Fine-grained token 给 cron-job.org 用，**不要复用仓库里的 `PAT` Secret**：
  - 地址：[https://github.com/settings/personal-access-tokens/new](https://github.com/settings/personal-access-tokens/new)
  - `Repository access` 选择 `Only select repositories`，只勾选你的 mimotion fork
  - `Repository permissions` 里把 `Actions` 设为 `Read and write`（触发 `workflow_dispatch` 只需要这个权限）
  - 有效期建议设短一些（如 90 天），到期记得续期
- 这个 token 只用于 cron-job.org 调用 GitHub API，**不需要**添加到 GitHub Secrets。

#### 2、cron-job.org 端配置

- 注册 / 登录 https://cron-job.org/en/ ，点击创建 cronjob：
  - **Title**：随意，例如 `mimotion 刷步数`
  - **Address**：
    ```
    https://api.github.com/repos/<你的用户名>/<仓库名>/actions/workflows/run.yml/dispatches
    ```
  - **Request method**：`POST`
  - 进入 **Advanced / 进阶** 设置：
    - **Time zone**：`Asia/Shanghai`（关键，这样下面的 cron 就是北京时间）
    - **HTTP headers** 逐条添加：
      | 名称 | 值 |
      |---|---|
      | `Accept` | `application/vnd.github+json` |
      | `Authorization` | `Bearer <上一步生成的token>` |
      | `X-GitHub-Api-Version` | `2026-03-10` |
      | `Content-Type` | `application/json` |
    - **Request body / 请求体**：
      ```json
      {"ref":"master"}
      ```
      `ref` 填你的默认分支名（不确定就在仓库首页看分支下拉框）。
  - **Schedule**：自定义，按北京时间设置。例如每天 `8,10,12,14,16,22` 点整执行，填 `0 8,10,12,14,16,22 * * *`；如果界面是勾选式，就勾选对应小时、分钟选 `0`。
  - 可以打开 `Save responses` 方便排查，GitHub 成功时返回 `200`（带 workflow_run_id）。
- 保存后先点 `Run now` / `Test` 测试，然后去仓库 Actions 确认 `刷步数` 多了一条 `workflow_dispatch` 记录。

#### 3、几个说明

- 原来的 `CRON_HOURS` Variable 和 `Random Cron` 工作流都不再需要；`cron_change_time` 现在只记录每次执行的时间，不再改写 `run.yml`。
- 根据 cron-job.org 的服务条款，header / body 里的 token 属于用户自己保管的敏感信息，所以务必用权限最小、有效期短的专用 token。
- cron-job.org 也可能有秒级到几十秒的延迟，但不会像 GitHub `schedule` 那样排队数小时。

### 五、手动触发测试工作流

- 前往Actions,左侧选择 `刷步数`，快捷链接：[https://github.com/${你的github用户名}/mimotion/actions/workflows/run.yml](../../actions/workflows/run.yml)
- 新fork的仓库默认未启用工作流，进入Actions后点击 `I understand my workflows, go ahead and enable them` 启用，然后左侧选择 `刷步数` 之后，再点击 `enable workflow` 启用工作流。请确保开启工作流，否则不会定时执行。
- 点击右侧的`Run workflow`触发执行，触发后刷新即可查看执行记录。验证是否正确配置并执行刷步数。

### 六、感谢列表

本项目基于 `https://github.com/xunichanghuan/mimotion(已被ban)` 和 [https://github.com/huangshihai/mimotion](https://github.com/huangshihai/mimotion) 项目修改，特此感谢

新版本登录需要加密，感谢[https://github.com/hanximeng/Zepp_API/blob/main/index.php](https://github.com/hanximeng/Zepp_API/blob/main/index.php) 里面提供的aes加密密钥。大家可以去给作者点个star

### 七、同步最新代码

- 点击仓库界面上的 `Sync fork`，找不到的话直接Ctrl+F网页查找
- 然后点击 `Update branch` 或者 `Discard xxx commits`等待同步完成即可，如有其他提示请自行按提示操作。请不要提交 **pull request**
- 当配置了 `AES_KEY` 之后，因为每个人的仓库里面到会保存一份 `encrypted_tokens.data`，更新代码会被覆盖。为了避免数据丢失，请提前备份，在更新完成后将它重新提交到仓库中，然后再触发workflow。
- 同步更新后请自己再次仔细阅读README，配置项目修改等请自行对比，更新后因为配置不正确导致无法运行请不要找我

## 注意事项

1. 每天运行几次完全由 cron-job.org 的 Schedule 决定（时区选 `Asia/Shanghai`，填的就是北京时间），`run.yml` 里已没有 `schedule`，不用担心 UTC 换算或同一小时重复执行。

2. 多账户的数量和密码请一定要对上 不然无法使用!!!

3. cron-job.org 里时区选 `Asia/Shanghai`，不需要再手动换算成 UTC；如果改用其他定时服务，才需要把北京时间减 8 小时。

4. 如果支付宝没有更新步数，到小米运动->设置->账号->注销账号->清空数据，然后重新登录，重新绑定第三方。建议去开头提到的网站测试账号是否正常

5. 小米运动不会更新步数，只有关联的会同步！！！！！

6. 请各位在使用时Fork[当前仓库](https://github.com/TonyJiangWJ/mimotion/)，防止出现不必要的bug.

7. 请注意，账号不是 [小米账号]，而是 [小米运动/ZeppLife] 的账号。

8. 最大步数和最小步数随着时间线性增长，默认在北京时间22点达到最大值（即22点执行时随机范围为 MIN_STEP~MAX_STEP）。可以通过 CONFIG 中的 `FULL_STEP_HOUR` 改这个时间点，例如设为 8，则 8 点起每次执行都是 MAX_STEP 步。注意：如果定时任务只跑到 8 点就停，且想让 8 点刚好刷满 22000 步，把 `FULL_STEP_HOUR` 设为 8、`MIN_STEP` 和 `MAX_STEP` 都设为 22000 即可；0 点那次会刷 0 步，介意的话把 cron 起始小时改成 2。

9. cron-job.org 发起请求后，GitHub 还需要排队启动 runner，可能有几十秒到几分钟的延迟；但不会像 GitHub 自带 `schedule` 那样在高峰排队一两个小时。

10. 新版本接口有限制，同ip登录过多账号可能会429，请自行测试。

### 查看执行记录

- 前往 [Actions](../../actions) 可以查看所有工作流的执行历史
  - `刷步数 #41: workflow_dispatch` 代表由 cron-job.org 调用 API 触发，`刷步数 #33: Manually run by xxx` 代表在网页上手动触发
- 点击其中一条记录，可以查看执行详情，这里以 `刷步数` 为例：
  - 详情界面 `Jobs` 可以查看到一个 `build` ，点击它查看执行步骤
  - 执行步骤中主要关注 `开始` ，点击 `开始` 展开详情
  - 展开后便可以查看到执行日志，如果执行成功，则会显示每个账号当前随机的步数是多少
  - 如果执行失败，则需要根据实际情况分析具体失败原因
- 工作流 `执行记录`（原 `Random Cron`）会在 `刷步数` 执行成功后触发，把本次触发方式和时间写入 `cron_change_time` 并提交。这一步失败的主要原因是 `PAT` Secret 配置不正确，其余请见执行日志。
- 运行完毕后可以查看 `cron_change_time` 文件的内容，示例如下：
  ```log
  trigger by: workflow_run
  schedule by: cron-job.org (Asia/Shanghai)
  current system time:
  UTC: 26-12-02 02:13:05
  北京时间: 26-12-02 10:13:05
  ```
- 如果 cron-job.org 的任务没有按预期触发，先在 cron-job.org 的 `History` 里看请求返回码：`200` 表示 GitHub 已接受触发；`401/403` 检查 token 权限或是否过期，`404` 检查仓库名 / workflow 文件名 / 分支名。
