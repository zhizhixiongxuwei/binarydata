# binarydata

用于验收二进制检测工具的 Git 仓库拉取和组件扫描功能。

在「同源性分析扫描 → Git 仓库拉取」中填写 `https://github.com/zhizhixiongxuwei/binarydata.git`，分支填 `main`，保存后点击「拉取最新文件」。预览应列出 5 个待扫描文件和 2 份 SBOM。同目录、同名的 SBOM 会显示为对应 DLL 的建议清单。选中要扫描的文件后提交任务，即可查看组件、版本、许可证和已知漏洞。

| 样本路径 | 组件来源 | 许可证 |
| --- | --- | --- |
| `jars/commons-text-1.9.jar` | [Apache Commons Text 1.9](https://central.sonatype.com/artifact/org.apache.commons/commons-text/1.9) | Apache-2.0 |
| `jars/commons-io-2.11.0.jar` | [Apache Commons IO 2.11.0](https://central.sonatype.com/artifact/commons-io/commons-io/2.11.0) | Apache-2.0 |
| `jars/commons-compress-1.24.0.jar` | [Apache Commons Compress 1.24.0](https://central.sonatype.com/artifact/org.apache.commons/commons-compress/1.24.0) | Apache-2.0 |
| `dll/Newtonsoft.Json.dll` | [Newtonsoft.Json 12.0.3](https://www.nuget.org/packages/Newtonsoft.Json/12.0.3) (`net45`) | MIT |
| `dll/YamlDotNet.dll` | [YamlDotNet 13.7.1](https://www.nuget.org/packages/YamlDotNet/13.7.1) (`net45`) | MIT |

JAR 保留原包里的 `META-INF/LICENSE.txt` 和 `META-INF/NOTICE.txt`。DLL 旁附有原包的许可证文本及供扫描使用的 CycloneDX SBOM。漏洞结果取决于扫描服务使用的漏洞数据库版本。
