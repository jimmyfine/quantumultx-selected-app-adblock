# Quantumult X 一键导入

点开此链接，可把本仓库的过滤与重写资源添加到 Quantumult X；它使用官方 `add-resource`，保留现有资源，不替换整份配置。

**一键添加：** [https://quantumult.app/x/open-app/add-resource?remote-resource=%7B%22filter_remote%22%3A%5B%22https%3A%2F%2Fraw.githubusercontent.com%2Fjimmyfine%2Fquantumultx-selected-app-adblock%2Fmain%2Ffilter.snippet%2C%20tag%3D%E7%B2%BE%E9%80%89App%E5%8E%BB%E5%B9%BF%E5%91%8A-%E8%BF%87%E6%BB%A4%2C%20enabled%3Dtrue%22%5D%2C%22rewrite_remote%22%3A%5B%22https%3A%2F%2Fraw.githubusercontent.com%2Fjimmyfine%2Fquantumultx-selected-app-adblock%2Fmain%2Frewrite.snippet%2C%20tag%3D%E7%B2%BE%E9%80%89App%E5%8E%BB%E5%B9%BF%E5%91%8A-%E9%87%8D%E5%86%99%2C%20enabled%3Dtrue%22%5D%7D](https://quantumult.app/x/open-app/add-resource?remote-resource=%7B%22filter_remote%22%3A%5B%22https%3A%2F%2Fraw.githubusercontent.com%2Fjimmyfine%2Fquantumultx-selected-app-adblock%2Fmain%2Ffilter.snippet%2C%20tag%3D%E7%B2%BE%E9%80%89App%E5%8E%BB%E5%B9%BF%E5%91%8A-%E8%BF%87%E6%BB%A4%2C%20enabled%3Dtrue%22%5D%2C%22rewrite_remote%22%3A%5B%22https%3A%2F%2Fraw.githubusercontent.com%2Fjimmyfine%2Fquantumultx-selected-app-adblock%2Fmain%2Frewrite.snippet%2C%20tag%3D%E7%B2%BE%E9%80%89App%E5%8E%BB%E5%B9%BF%E5%91%8A-%E9%87%8D%E5%86%99%2C%20enabled%3Dtrue%22%5D%7D)

导入后还需将 `mitm-hostname.txt` 中的主机名加入 QX 的 MITM 设置，并按 QX 提示安装、信任证书。QX 官方 `add-resource` 链接只支持添加远程 server/filter/rewrite 资源，不能通过该链接写入 MITM 主机名。

资源文件：[`filter.snippet`](filter.snippet) · [`rewrite.snippet`](rewrite.snippet) · [`mitm-hostname.txt`](mitm-hostname.txt)
