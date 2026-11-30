# 【首发】最新批量注册 Muse 教程帖（附 Muse 批量注册提示词）

> **来源：** <https://linux.do/t/topic/3220689>  
> **作者：** ysy114514（y）  
> **发布时间：** 2026-11-22 13:40:54（UTC+8）  
> **整理时间：** 2026-11-30  
> **说明：** 本文整理自原帖主帖，保留原文步骤、提示词、常见问题及图片链接。具体操作请以原帖最新内容为准。

---

## 参考帖

- [经验分享：有邮箱就行，无需绑卡，无需身份验证，对节点没有要求，人人都可以做的最简单注册 Muse 的方法（小学生跟着做也可以学会自己免卡注册 Muse 了）](https://linux.do/t/topic/3154849)
- [用 Muse 自动注册 Muse.ai，成功了！这套提示词直接拿去用](https://linux.do/t/topic/3207107)
- [Muse 注册，解决 “You can’t create a new account right now.” 的方法](https://linux.do/t/topic/3160796)

> **只能用谷歌邮箱！Muse 流程已完全跑通！是目前（11/22 15:33）最新的全链路批量注册方案。**
>
> **别改我等级了，这帖本身就是给 AI 参考的。**
>
> **问问题前看看底下的常见问题和坑。**
>
> 无法大批量注册，只适合搞几个自用，一个 Gmail 注册到 7–10 个就黑了。

## 注册步骤

1. 打开 <https://shifter.io/cn/web-proxy>，在网站框输入 `muse.ai`，地区选择**香港**，点击“浏览”。
2. 通过人机验证。
   - **2.1** 如果弹出 “The connection could not be established. Select Reload to try again; your remaining allowance is preserved”，就用**新的 Profile**启动内置浏览器重试（Muse），或打开无痕浏览操作（人工）。
3. 输入要注册账号的邮箱，点击“继续”。
   - **3.1** 点击后 Muse 网页报任意错误：点击 Shifter 内部浏览器的刷新。
4. 在邮箱接收验证码，填入验证码，点击“继续”。
5. 进入资料填写页面。姓名可以随意填写，出生日期需要填写 **大于 18 岁**的真实日期，然后继续。
   - **5.1** 如果弹出 “You can’t create a new account right now.”，就更换地区，使用**不支持 Muse 的地区**（例如新加坡）重新尝试。不要用支持地区。如果更换后仍然不行，说明邮箱可能已经黑了。
6. 界面会报错（“Something went wrong”），点击 Shifter 内部浏览器的**后退按钮**，一定要后退。

   ![Shifter 内部浏览器后退按钮示意](https://cdn3.ldstatic.com/original/4X/d/6/b/d6b0e71ec9d1f45276b231354995c534e175afb8.png)

   - **6.1** 后退后仍然报错：刷新 Shifter 网页（不是 Shifter 内部页面，而是打开 Shifter 的外部浏览器页面），重新执行本教程。
7. 出现等候名单提示时，**不要点击加入名单**。把 URL 重新改为 `muse.ai`，地区选择**日本**，重新访问。
   - **注意：使用 Muse 操作时，请换新 Profile 启动新浏览器执行本步骤。**
8. 重新注册并输入验证码，会提示关联已有 Meta 账户，点击“继续”。界面会报错（“Something went wrong”），点击 Shifter 内置浏览器的**后退按钮**，一定要后退。

   ![Shifter 内部浏览器后退按钮示意](https://cdn3.ldstatic.com/original/4X/d/6/b/d6b0e71ec9d1f45276b231354995c534e175afb8.png)
9. 点击 “Get Started”，注册完成。

   ![注册完成示意](https://cdn3.ldstatic.com/original/4X/0/8/f/08f7ae6ad8ee611c89c3edaa938da8c1a269134f_2_690x470.jpeg)

   > Muse 注册时根据提示词使用 Browser.lol；人工注册可忽略。

10. 关闭 Shifter，不要在 Shifter 里操作接下来的步骤。在你自己的浏览器中打开 `muse.ai`，登录刚注册的账户，然后点击左下角“设置”，在“兑换邀请码”中兑换邀请码。
    - 邀请码可在 [Muse 邀请码集中帖](https://linux.do/t/topic/3150300)最新楼层获取。
    - **Muse 操作请以提示词为准，细读提示词。**
11. （可选，适合单 Google 邮箱批量注册）点击左下角“设置”，依次进入“通用”→“Meta 账户”→“登录和安全”→“联系方式”。
    - 选择“添加新的联系信息”→“添加电子邮件”，输入临时邮箱并完成验证码验证。
    - 新邮箱验证成功后，返回“联系方式”，点击旧的注册邮箱并选择“删除电子邮件”，完成换绑。

## Muse 注册 Muse 提示词（修改中括号中的内容）

> **注意！Muse 可能不认真读提示词。Muse 注册时出现问题，请先看帖子尾部的常见问题；出现问题先让 Muse 重新看教程和提示词，让它自己检查是否理解错误。提问前先看一下！**

```text
# Muse.ai 自动注册任务

请严格按照以下教程，帮助我完成 Muse.ai 账号注册：

**注册教程：** https://linux.do/t/topic/3220689

**注册邮箱：** 【？@gmail.com】

**我需要用单个邮箱批量注册，本次数量是：**【2/不需要】

**我的换绑邮箱说明：** 【无需换绑/给出你的换绑邮箱/给出临时邮箱网页等，这里自己写说明】

**人机验证通过方法：** 【我过验证/你过验证（muse会卡在人机验证那里）】

### 执行要求

1. 先完整阅读教程，严格按照教程中的1-10步流程执行，不要重复询问我已经提供的信息。如果我需要批量注册请执行11步，否则忽略。
2. 使用我提供的邮箱注册，尽可能自主完成所有浏览器操作。
3. 需要填写姓名时，你随机生成英文 First name 和 Last name，并自动填写，不需要向我询问姓名。
4. 出生日期使用符合平台要求的真实出生日期，按照月 / 日 / 年格式填写。
5. **邮箱验证码是唯一常规人工干预环节**：收到验证码后立即暂停，主动向我索取发送到注册邮箱的 6 位验证码。保持当前注册页面和会话，收到验证码后继续执行。
6. 遇到报错、页面异常或其他问题时，优先参考教程中的解决办法，不要随意刷新或关闭页面。
7. 如shifter出现“The connection could not be established. Select Reload to try again; your remaining allowance is preserved”或显示404 not found则必须用全新的profile开新浏览器操作。禁止只换会话，必须更换全新profile浏览器操作
8. 10-11步不要直接用内置浏览器打开muse.ai等网站，用内置浏览器打开https://browser.lol/en，开一个免费会话并完成10-11步。**免费会话关掉登录就没了，登录+兑换+换绑必须一次会话连续做完，中间不要关闭、不要刷新Browser.lol页面！只操作云端Chrome里面的页面，不要操作Browser.lol外层页面。验证按钮和删除按钮点一下就行，转圈是假卡，点完去Contact Info核对结果，不要干等、不要反复点。登录码如果提示过期或被拒绝，不要在同一页反复点重发，退回登录页重新输入邮箱要一个新码再登。最后重新登录核对一遍：Contact Info里只剩新邮箱，旧邮箱已经不在列表里，才算换绑完成。**
9. 注册中出现任何问题只进行2次重试。重试后仍失败则停止整个流程并告诉用户。提示用户查看教程尾部常见问题并给出教程链接。

### 最终目标

尽可能全程自动完成注册，直到成功进入 Muse.ai 主界面，并确认账号是否能够正常使用。

**现在开始执行：先阅读教程，然后直接开始操作。除邮箱验证码及必要的真实信息确认外，不要频繁向我请求人工干预。如无特殊说明则完成所有步骤。**
```

> 跑了两个，熟悉环境以后 10 分钟一个。

![实际运行截图](https://cdn3.ldstatic.com/original/4X/d/1/b/d1bf1ff2a340ffb07e7036a52f775052255714cf_2_247x500.jpeg)

## 常见问题（提问前先看）

1. **Muse 拒绝：** 可能是记忆/Soul 问题。检查记忆里有没有敏感记录，删除或直接明确禁止读取记忆后再试（原作者未遇到，理论上有效）。

   ![Muse 拒绝问题示意](https://cdn3.ldstatic.com/original/4X/6/c/8/6c84fd560bcb2b58f6b10908064c17e6693b642b_2_690x460.png)

2. **Something went wrong / You can’t create a new account right now：** 使用 Gmail；如果仍然出现，说明 Gmail 可能已经黑了。
3. **The connection could not be established. Select Reload to try again; your remaining allowance is preserved：** 让 Muse 使用新的 Profile 启动浏览器；如果是人工操作，就打开无痕浏览。
4. **后退还是错误 / 在 muse.ai 输入邮箱出现任意错误：** Shifter 崩了。让 Muse 刷新 Shifter；仍然不行就让 Muse 使用新 Profile 启动浏览器重试。人工操作可以打开无痕浏览。

## 购买成品号

购买成品号（Gmail + 纯正家宽，几乎无风控，非本教程方法）：[商品详情 - LD 士多](https://ldcstore.com/product/43570031-0f63-4c9f-ba79-f3e8065ff1f2)

---

**原帖链接：** <https://linux.do/t/topic/3220689>
