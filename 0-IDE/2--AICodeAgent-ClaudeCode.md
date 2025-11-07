#  claudecode
[https://www.yuque.com/gtasmhe/rqevgd/rrki8olgad4rzuu8?singleDoc#](https://www.yuque.com/gtasmhe/rqevgd/rrki8olgad4rzuu8?singleDoc#)  《欢迎使用 Claude Code 开始您的 AI 编程之旅》
{
[[--API-key--]]
![[环境变量-apikey.png]]

使用记录查询： [https://code.ppchat.vip](https://code.ppchat.vip)
}

# 安装步骤
## MAC
[[2-1--MAC claudecode install]]

[[2-2--CLAUDE]]
## ==2-0--win11 claudecode install==
### win git

**1️⃣****【此步骤在桌面】下载git 建议默认安装c盘 以防报错**

访问 [https://git-scm.com/downloads/win](https://git-scm.com/downloads/win)，安装时全都下一步，不要修改路径
### win nodejs

**2️⃣****【此步骤在桌面】下载nodejs 建议默认安装c盘 以防报错**

访问 [https://nodejs.org/zh-cn/download](https://nodejs.org/zh-cn/download)，安装时全都下一步，不要修改路径

3️⃣**【此步骤在cmd界面】****验证安装情况**

打开Windows PowerShell（蓝色图标），执行以下命令验证安装情况：

```
node -v
npm -v
```

若提示「No suitable shell found」，是git没装好。请将 `CLAUDE_CODE_GIT_BASH_PATH=C:\Program Files\git\bin\bash.exe` 设置到系统环境变量中，重启终端再试。依旧无效，重装git，重启终端后再试
### win powershell cc

4️⃣【此步骤在cmd界面】卸载已安装的Claude Code（未安装请跳过）安装过官方包的无需卸载

```
npm uninstall -g @anthropic-ai/claude-code
```

5️⃣【此步骤在cmd界面】==安装官方原版包==

```
npm install -g @anthropic-ai/claude-code


如果无法下载，网络有问题可以用以下命令（关闭魔法）
npm install -g @anthropic-ai/claude-code --registry https://registry.npmmirror.com


验证安装命令
claude --version
```

### 环境变量 key
6️⃣**【此步骤在控制面板】设置Windows系统环境变量**

需要设置以下三个环境变量：
```
//sk-pLtPbIJNIC1vEHiV0sjxlvBcrmsxzknipBw8KFGQqGOJdwwX----

ANTHROPIC_AUTH_TOKEN 
ANTHROPIC_API_KEY

ANTHROPIC_BASE_URL https://code.ppchat.vip
```

- 变量名：`ANTHROPIC_AUTH_TOKEN`，变量值：`你的key`
- 变量名：`ANTHROPIC_API_KEY`，变量值：`你的key`
- 变量名：`ANTHROPIC_BASE_URL`，变量值：`https://code.ppchat.vip`

设置方法见上文「预备知识：修改环境变量」

保存好环境后重启终端，输入claude打开！！！！

**7️⃣****新开一个cmd界面，开始享受Claude Code**

**在cmd里面**输入claude，然后回车运行，问你是否要用这个API key，选完**Yes**然后一路回车就可以开始使用了！

![](https://cdn.nlark.com/yuque/0/2025/png/44657773/1755747703140-2ba3aa03-eade-4fa7-941f-4156adcef210.png)

#### ✅开始使用

安装完成后，您可以在任何项目目录中开始使用 Claude Code：

```
# 导航到您的项目
$ cd your-project-folder

# 启动 Claude Code
$ claude
```

### **Claude code如何接入Vscode和cursor**

##### 安装好claude code后打开vscode或者cursor按ctrl＋shift＋X打开扩展搜索claude下载Claude Code for VSCode

![](https://cdn.nlark.com/yuque/0/2025/png/44657773/1755499800847-569306d8-3c6b-46c9-96bf-bbdf5b395e7e.png)

下载Claude Code for VSCode插件并安装，安装好之后打开自己的项目，点击箭头处即可像终端一样使用claude code，**Cursor****和****vscode****使用一样的方法接入****claude code**

![](https://cdn.nlark.com/yuque/0/2025/png/44657773/1755499814216-97716375-33b4-4229-a897-2bd5f750e337.png)

### .claude 配置
vscode使用方法：

在.claude文件夹下创建config.json加入

{

"primaryApiKey": "1"

}


==新版本 vscode插件无法进入界面解决方案：==

在～/.claude/config.json填入: 
{ 
"primaryApiKey": "sk-api" 
}
