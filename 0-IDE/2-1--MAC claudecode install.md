# 系统要求
macOS 10.15+ 系统 或 Linux 系统

# **下载安装nodejs**
访问 [https://nodejs.org/zh-cn/download](https://nodejs.org/zh-cn/download)，安装时全都下一步，不要修改路径

选择**macOS**系统，默认版本**v22**就行，左下角点击下载**安装程序**，然后运行安装。

![[mac-nodejs.png]]

# **打开终端**
使用 Cmd+Space 搜索 "Terminal" 或在 应用程序 > 实用工具 中找到终端

## **卸载已安装的Claude Code（未安装请跳过）**
npm uninstall -g @anthropic-ai/claude-code

## **安装官方原版包**

sudo npm install -g @anthropic-ai/claude-code
claude --version

## **设置环境变量（推荐用这个）**
**复制下面代码，把****sk-****换成你的****sk-****，然后全部复制一起粘贴进mac终端，再回车运行**

echo 'export ANTHROPIC_AUTH_TOKEN="sk-"' >> ~/.zshrc
echo 'export ANTHROPIC_API_KEY="sk-"' >> ~/.zshrc
echo 'export ANTHROPIC_BASE_URL="https://code.ppchat.vip"' >> ~/.zshrc
source ~/.zshrc

# 保存好环境后重启终端，输入claude打开！！！！
![[mac-cc-erro.png]]
vi ~/.claude/settings.json

//下面的两个sk-替换
{
  "env": {
    "ANTHROPIC_API_KEY": "sk-",
    "ANTHROPIC_BASE_URL": "https://code.ppchat.vip"
  },
  "permissions": {
    "allow": [],
    "deny": []
  },
  "apiKeyHelper": "echo 'sk-'"
  }
  
  替换完成后把上面的json粘贴到~/.claude/settings.json文件中，保存然后运行claude就行。