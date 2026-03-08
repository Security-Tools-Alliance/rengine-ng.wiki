# 🗄️ Adding External Tools (deprecated)

> [!WARNING]
> **Deprecated / Removed as of v3.0.0**
>
> Adding external tools (Tools Arsenal) has been removed. Tools are now provided by **Secator**. Use [Usage Secator](usage-secator) for scan workflows and tasks.
>
> The following content is kept for historical reference only.

reNgine-ng previously supported adding external subdomain discovery tools. Tools can be fetched from either Github or Go.

Click on Settings > Tools Arsenal Section. Arsenal Section is dedicated for external tools that reNgine-ng uses. You can use this section to update the tools or add any external tools.

![](static/usage/add_tool_0.png)

Click on `Add New Tool` button.

![](static/usage/add_tool_1.png)

## 📋 Add tool Fields

- **Tool Name:** Your tool Name
- **Tool Category:** If your tool is a subdomain gathering tool, you need to choose this yes.
- **Github URL:** Tool Github URL
- **Tool Logo URL:** Tool Logo URL Ex. https://toolname.com/logo.png
- **Tool License URL:** Tool License URL Ex. https://github.com/Security-Tools-Alliance/rengine-ng/blob/master/LICENSE
- **Description:** Tool Description, what this tool does.
- **Installation Command:** Installation commands such as `git clone` or `curl` or `pip` or `go get`.

    If the tool has to be installed using github clone, then your installation command would be

    `git clone https://github.com/user/tool`

    If the tool has to be installed using go, the your installation command would be

    `go install -v github.com/tool@latest`

> [!CAUTION]
> Please note that, `go get` command is no longer supported by go. Instead you should use go install. [Learn why!](https://go.dev/doc/go-get-install-deprecation)

- **Update Command:** Update command for the tool.

    If the tool was installed using git clone, it is recommended to use <code>git pull</code> for updating.

    If the tool was installed using go, it is recommended to use the same command as go install.

    If the tool has any other update command, you can also use them here.

- **Version Lookup Command:** This will be used for determining the current version and compare with the latest version and to notify if any tool update is available.

    Examples include

    - `python3 tool.py -v`
    - `tool -v`
    - `tool --version`

- **Version Match Regex:**

    reNgine-ng needs version match regex to find out if there is any update available or not. You can check how the tool displays the version number and we can generate the regex for you, or you can do that manually as well.
    If version regex is not given, reNgine-ng will not be able to check the updates automatically. However, you can still force update the tools.

    See, how the tool names the release version. https://github.com/user/tool/releases

    - For version numbers like `v1.2/V1.2/1.2` use regex `[vV]*(d+.)?(d+.)`
    - For version numbers like `v1.2.3/V1.2.3/1.2.3` use regex `[vV]*(d+.)?(d+.)?(*|d+)`
    - For version numbers like `v1.2.3.4/V1.2.3.4/1.2.3.4` use regex `[vV]*(d+.)?(d+.)?(*|d+)?(*|d+)`


- **Subdomain Gathering Command:**
    reNgine-ng needs to know how this tool accepts target and output the subdomain results.

    Use the below syntax wherever required.

    - {PATH}, Use this if your tool is github cloned. Example. python3 {PATH}/subdomain.py
    - {TARGET}, Use this for the command-line arg that takes in domain as input target. Example. subfinder -d {TARGET}
    - {OUTPUT}, Use this for the command-line arg that takes the output arg. Example. subfinder -d {TARGET} -o {OUTPUT}
    - {PROXY}, Use this if your tool supports proxy. Example. tool_name -p {PROXY}

    You can use the combinations of the above syntax and also you can use any other command-line argument that your tool supports.


> **Historical note:** The following sentence described the old (removed) behaviour. It is kept for reference only. In 3.0+, tools are provided by Secator; there is no "Scan Engine" or "uses_tools" configuration.
>
> ~~To use this tool, simply use this toolname on Scan Engine `uses_tools` section.~~
