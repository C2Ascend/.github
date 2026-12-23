<img src="https://raw.githubusercontent.com/C2Ascend/.github/main/profile/cover.svg" alt="C2Ascend · 昇腾算子优化社区" width="100%">

<p align="center"><img src="https://raw.githubusercontent.com/C2Ascend/.github/main/profile/partners.png" alt="C²Flow 驭算智能与光明实验室" width="520"></p>

<p align="center"><strong>上海国创驭算</strong> 与 <strong>深圳光明实验室</strong> 联合发布</p>

C2Ascend 专注于昇腾 NPU 上的 AI 推理算子优化。开发者可以从一个算子开始，阅读代码、验证精度，并在自己的设备上比较不同实现的耗时。

## 首发项目 · [c2ascend-omnikernel](https://github.com/C2Ascend/c2ascend-omnikernel)

项目收录了 **22 个扩散模型推理算子**，涵盖位置编码、注意力、条件调制、残差更新和视频 VAE。每个算子都配有 Triton 实现、PyTorch 参考和复测说明，无需下载模型权重。

可以先看 [Z-Image 的 QK 归一化](https://github.com/C2Ascend/c2ascend-omnikernel/blob/main/docs/operators/zimage_qk_rmsnorm.md)，比较直接读取切片和先复制再计算两种写法的耗时。

欢迎分享你在昇腾上的复测结果，尤其是 QKV 打包和视频帧补零。请在[复测报告](https://github.com/C2Ascend/c2ascend-omnikernel/issues/new?template=performance.yml)中附上输入形状、设备型号、软件版本和复现命令。

[浏览算子目录](https://github.com/C2Ascend/c2ascend-omnikernel#算子目录) · [在昇腾上复测](https://github.com/C2Ascend/c2ascend-omnikernel/blob/main/docs/verification.md#ascend) · [反馈问题](https://github.com/C2Ascend/c2ascend-omnikernel/issues)
