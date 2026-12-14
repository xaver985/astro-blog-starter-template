---
title: "我为什么选择 Fastmail"
description: "用过 Google Workspace、Office 365、Proton 和 Tuta 之后，我把域名邮箱放在了 Fastmail。平时在手机上用 FairEmail 收发邮件，每天早上再让 AI 帮我看一遍。"
pubDate: "Dec 14 2026"
lang: "zh-CN"
---

我在手机上用 [FairEmail](https://email.faircode.eu/) 看邮件，每天早上还会让 AI 把过去一天的邮件读一遍，给我写份摘要。选邮箱的时候，光是要照旧做这两件事，就让我放弃了两家用过的邮箱服务。

之前写[我手里的其他域名](/blog/other-domains/)时提到，我买的域名大多用来做邮箱。给自己一个人用的域名邮箱，我前后试过 Google Workspace、Office 365、Proton Business Standard 和 Tuta Mail 个人版，最后选了 [Fastmail](https://www.fastmail.com/)。

## Google Workspace 和 Office 365

这两家我没继续用，原因差不多。我想给自己的域名配个邮箱，订下来却连带买了一整套企业服务。平时收发邮件用得上，剩下好些服务我一个人根本用不到。为了一个邮箱一直订着整套服务，我觉得有点浪费。

## Proton 和 Tuta

Proton 和 Tuta 在隐私和保密方面都做得很好。我碰到的一个麻烦是，我没法像添加其他邮箱那样，把账号填进 FairEmail 就开始收信。

FairEmail 通过 IMAP 收信，通过 SMTP 发信。[Tuta 不支持这两个协议](https://tuta.com/support#imap)。Proton 倒是有个 [Proton Mail Bridge](https://proton.me/mail/bridge)，装在电脑上，邮件客户端就能通过 IMAP 和 SMTP 连到本机的 Bridge。可我用 FairEmail 的地方是 Android 手机，没法在手机上装个 Bridge 这么用。

还有每天早上的邮件摘要。我得让 AI 能查到邮件，碰上一件事来回发了好几封邮件，还得把前面的邮件也翻出来看。我当时找了一圈，没找到这两家有能直接接进我那套定时任务的 MCP。

为了让 AI 帮我总结邮件，我本来就打算把邮件正文交给它读。邮件加密存储，连邮箱服务商也看不到正文，这当然很好。只是按我自己的威胁模型（threat model），我用不着这么高的保密程度。要为此换掉手机上惯用的邮件客户端，再另想办法做每天的摘要，我觉得不值。

## 换到 Fastmail 以后

Fastmail 支持 IMAP 和 SMTP，手机上照旧用 FairEmail。几个域名也能放在同一个账号下。比如博客首页留的是 hello@lewisw.net，平时用的主邮箱在 sv.je，两个地址的信可以一起收。有人从博客上找到我，给 hello@lewisw.net 写信，我也可以直接用这个地址回过去。

每天早上的摘要接上 Fastmail 的 MCP 就能跑。我还在用 Gmail，所以[这个定时任务](/blog/ai-scheduled-tasks/)每天会把两边的邮件一起看一遍。Fastmail 这边除了收件箱，还要翻一下 Mailing List 文件夹。要是同一条游戏打折提醒两个邮箱都收到了，摘要里列一次就行。

我给这个任务定了条规矩，AI 读邮件时不改已读状态。这样早上看完摘要，知道哪几封值得点开，回到手机上的 FairEmail 里，一眼就能看出哪些是我自己还没读过的。
