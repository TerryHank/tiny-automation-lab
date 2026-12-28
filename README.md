# 小店与自动化实验室

这是一个中文技术交流区。做门店软件、写工具、管理设备，或只是遇到一个反复出错的小问题，都可以从一个能复现的例子开始。

**[进入讨论区](https://github.com/TerryHank/tiny-automation-lab/discussions)　·　[发起新话题](https://github.com/TerryHank/tiny-automation-lab/discussions/new/choose)**

## 动手试试

**拼豆要备多少颗？** [点开 29 × 29 格的小鸟](https://terryhank-studio.tender-mole-7796.chatgpt.site/#one-yuan)，分别点 F11 和 A20。一个色号用了 148 颗，另一个用了 132 颗。再看[完整图纸](https://terryhank-studio.tender-mole-7796.chatgpt.site/bird-sheet.png)，把斜角接触的格子当作没连上，三颗小星星里有几颗能跟小鸟连成一整块？

**库存差一颗，为什么会多买一包？** 八个人做同一张图，深色轮廓共需 1,184 颗。打开[免费备料计算器](https://magpieusercontent.com/a/pomljf3aa44mpo43)，把手头的 183 改成 184，再用[逐色表格](./bead-class/)核对答案。示例可替换为自己的库存，无需登录。也可以[看 22 秒演示](https://www.bilibili.com/video/BV1Em2pzYEJe/)。

**为什么越拼越偏？** [下载两张免费 A4 小鸟图纸](./paper-fit/)试量。29 根柱子只有 28 段间距。如果第一根对准了，纸却缩小了 4%，到最后一根会差多少？

**像素都一样，为什么一张照片能上传，另一张超大小？** [切换蓝底和白底示例](https://terryhank-studio.tender-mole-7796.chatgpt.site/#photos)，把两份 JPG 下载到本地，查看实际字节数。两张都是 295 × 413 像素。示例同时换了底色和压缩设置，大小差异不能只归因于换底。

上面的样例都可免费试。想用自己的图在电脑上操作，可在[一页工具间](https://yiyegongju.pages.dev/)按用途看样张、价格和使用限制。另有[离线版和定制服务的交付说明](https://github.com/TerryHank/tiny-automation-lab/discussions/4)。这里只讨论操作和结果，请勿发送个人照片。

**8 页工单拆完还是 8 页，怎么会漏了一页？** [看原文件、拆分清单和四份实际输出](./page-check/)。把第 6 页错填成第 5 页，试试只核总页数能不能查出来。

## 其他实验

| 你遇到的问题 | 动手试一试 | 可以聊什么 |
| --- | --- | --- |
| 顾客换了 5 次图，拼豆门店应该收几次费？ | [一分钟看 PixDol 后台](https://terryhank-studio.tender-mole-7796.chatgpt.site/#pixdol) | 第一次投屏和刷新图纸要如何区分 |
| 四笔收款合计没错，为什么还有单号对不上？ | [小店核对台](https://terryhank-check.tender-mole-7796.chatgpt.site/) | [同一笔订单分两次付](https://github.com/TerryHank/tiny-automation-lab/discussions/2) |
| 点了一次重试，队列为什么多了一条？ | [重试实验室](https://terryhank-lab.tender-mole-7796.chatgpt.site/) | [设备已执行，软件却没收到回执](https://github.com/TerryHank/tiny-automation-lab/discussions/3) |
| 动画角色怎样收起翅膀？ | [小羽的飞行与收翼动作](https://terryhank-studio.tender-mole-7796.chatgpt.site/#bird) | 给动画提一个动作问题 |

## 怎么提一个可复现的问题

按顺序写下四件事就够了。

- 给了什么输入？请用几行虚构样例。
- 做了哪一步操作？
- 你原本希望发生什么？
- 实际看到了什么？重复一次会怎样？

[先看交流约定](https://github.com/TerryHank/tiny-automation-lab/discussions/1)。这是公开讨论区。请勿上传真实账单、手机号、登录资料、设备密钥或客户文件。参与讨论免费，不自动加入其他群组。

## 例子里的数据

拼豆展示使用真实项目界面和模拟支付。核对台使用虚构订单。重试实验只演示队列写入，不控制实际设备。使用真实业务前应先用脱敏样例核对规则。
