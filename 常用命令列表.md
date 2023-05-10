你可以在右边寻找你想要的功能！

# 常用命令  

以下命令的触发形式均可在配置文件中修改，详情请见项目文档。   

## 1. `切换AI xxx`  
切换至另一个 AI 引擎。  
目前支持的有： 
* chatgpt-web - OpenAI ChatGPT 网页版
* chatgpt-api - OpenAI ChatGPT API 版
* bing-c  - New Bing (新必应对话风格-创造力)
* bing-p  - New Bing (新必应对话风格-精确)
* bing-b  - New Bing (新必应对话风格-平衡)  

在 2.2.5 开始，还支持：  
* yiyan - 百度 文心一言 网页版
* chatglm-api - 清华 ChatGLM-API 接口
* poe-sage - POE Sage 模型
* poe-beaver - POE GPT4 模型
* poe-claude2 - POE Claude2 模型
* poe-claude - POE Claude 模型
* poe-chinchilla - POE ChatGPT 模型
* poe-nutria - POE Dragonfly 模型
在 2.4.0 开始，支持：
* slack-claude - Slack 版的 Claude

## 2. `文本模式`  
开启后，接下来的消息都用文字的方式回复。  

## 3. `图片模式`
开启后，接下来的消息都用图片的方式回复。  

## 4. `图文混合模式`
开启后，接下来的消息都用图文混合模式的方式回复。  

2.2.5 版本起支持此功能。

开启后，接下来的消息会以图文混合的方式回复。  

使用图片的内容有：Markdown 消息、数学公式。

而正常的纯文本将以普通文本发送。  

## 5. `切换语音 xxx`

2.2.5 版本起加入此命令。  

切换机器人语音的音色。  

当 `xxx` 为 `关闭` 时，可以关闭语音功能。

音色列表取决于你所使用的语音引擎。

详情请阅读：[使用教程](https://chatgpt-qq.lss233.com/pei-zhi-wen-jian-jiao-cheng/wen-zi-zhuan-yu-yin)

## 6. `重置会话`  

清空机器人的记忆，重新开始聊天。  

## 7. `回滚会话`

相当于撤回消息，让机器人忘记你最后一次发的内容。  

## 8. `加载预设 xxx`

让机器人加载某个特定的预设。  对于预设的玩法，请见右侧菜单。  

## 9. `画xxx` 或 `画 + 一张图片`

最低版本: 2.2.0  

通过 DALLE 进行 AI 画图(需要你设置 OpenAI 的 api_key)

在 2.2.5 版本开始，当 AI 模型为 文心一言时，将使用文心一言的画图功能。  

## 10. `.预设列表`

查看机器人目前支持的预设。 


# 管理员命令

## 1. `.重新加载配置文件`  

让机器人的配置文件重新加载  

## 2. 额度相关命令  

请见右侧菜单

## 3. `.查询API余额`

该命令可用于查询 OpenAI API 的费用和使用情况。