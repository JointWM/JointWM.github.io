

<div align="center">
  <!-- <img src="assets/teaser.png"> -->

<h1>Xiaomi Auto World Model: A Joint World Model Integrating Reconstruction and Generation for Autonomous Driving</h1>

Xiaomi Auto World Model Team

</div>

<div align="center">

[![Page](https://img.shields.io/badge/%F0%9F%8C%90%20Project%20-Page-00bfff)](https://jointwm.github.io/)
[![Tech Report](https://img.shields.io/static/v1?label=Paper&message=PDF&color=red&logo=arxiv)](https://arxiv.org/pdf/2605.18137)
<!-- [![Model](https://img.shields.io/static/v1?label=%F0%9F%A4%97%20Model&message=HuggingFace&color=yellow)](https://huggingface.co/collections/robbyant/lingbot-world)
[![Model](https://img.shields.io/static/v1?label=%F0%9F%A4%96%20Model&message=ModelScope&color=purple)](https://www.modelscope.cn/models/Robbyant/lingbot-world-base-cam)
[![License](https://img.shields.io/badge/License-Apache--2.0-green)](LICENSE.txt) -->


</div>

**Abstract**: This report presents a unified technical system addressing the two core capabilities of world models for autonomous driving: world representation and world generation. For world representation, we propose WorldRec, a feed-forward reconstruction architecture driven by sparse scene queries that initializes structured queries in 3D space, aggregates cross-view and cross-temporal features, and yields compact yet high-fidelity 3D Gaussian scene representations. For world generation, we propose WorldGen, a two-stage training framework of bidirectional pretraining followed by causal fine-tuning through three progressive stages (Teacher Forcing, ODE distillation, and DMD), enabling high-quality online causal video generation in as few as 4 denoising steps. Building on both modules, we further introduce the Joint World Model, which deeply integrates WorldRec and WorldGen to achieve synergistic gains in generation stability, cross-frame consistency, and visual fidelity, providing a solid foundation for closed-loop simulation, data synthesis, and end-to-end training in autonomous driving..

![](assets/JointWM.png)


## 🔥 News
- 🔥 [2026-05-20] We release the technical report for Xiaomi Auto World Model!


## 🎬 Demo Results

### WorldRec

![](assets/worldrep.png)

* Driving-view reconstruction quality

<video src="assets/worldrec_replay_waymo1.mp4" controls width="100%"></video>
<video src="assets/worldrec_replay_waymo2.mp4" controls width="100%"></video>
<video src="assets/worldrec_replay_waymo3.mp4" controls width="100%"></video>

* Bird's-eye view reconstruction quality

<video src="assets/worldrec-rep1-new.mp4" controls width="100%"></video>
<video src="assets/worldrec-rep2-new.mp4" controls width="100%"></video>
<video src="assets/worldrec-rep3-new.mp4" controls width="100%"></video>

### WorldGen
![](assets/worldgen-training-stage.png)

* Long-tail animal scene generation

<video src="assets/worldgen_longtail.mp4" controls width="100%"></video>
<!-- <video src="assets/worldgen_tiger.mp4" controls width="100%"></video>
<video src="assets/worldgen_horse1.mp4" controls width="100%"></video>
<video src="assets/worldgen_horse2.mp4" controls width="100%"></video> -->


* Extreme weather scene generation

<video src="assets/worldgen_weather-merge.mp4" controls width="100%"></video>
<!-- <video src="assets/worldgen_weather1.mp4" controls width="100%"></video>
<video src="assets/worldgen_weather2.mp4" controls width="100%"></video>
<video src="assets/worldgen_weather3.mp4" controls width="100%"></video>
<video src="assets/worldgen_weather4.mp4" controls width="100%"></video>
<video src="assets/worldgen_weather5.mp4" controls width="100%"></video> -->

<!-- * Collision scene generation

<video src="assets/worldgen_collision1.mp4" controls width="100%"></video>
<video src="assets/worldgen_collision2.mp4" controls width="100%"></video>
<video src="assets/worldgen_collision3.mp4" controls width="100%"></video> -->

* Controllable long-horizon video generation (10Hz/30Hz, up to 1 minute)

<video src="assets/worldgen_control3.mp4" controls width="100%"></video>
<video src="assets/worldgen_control1.mp4" controls width="100%"></video>
<video src="assets/worldgen_control2.mp4" controls width="100%"></video>


### Joint World Model
![](assets/JointWM.png)

<video src="assets/JWM-1.mp4" controls width="100%"></video>
<video src="assets/JWM-2.mp4" controls width="100%"></video>
<video src="assets/JWM-3.mp4" controls width="100%"></video>


## 📖 Citation
If you find this work useful for your research, please cite our paper:

```
@article{zhou2026xiaomievworldmodel,
      title={Xiaomi EV World Model: A Joint World Model Integrating Reconstruction and Generation for Autonomous Driving}, 
      author={Lijun Zhou and Hongcheng Luo and Zhenxin Zhu and Cheng Chi and Mingfei Tu and Kaixin Xiong and Lei Gong and Zhanqian Wu and Zehan Zhang and Fangzhen Li and Hao Li and Yingying Shen and Jiale He and Haohui Zhu and Shan Zhao and Kai Wang and Zhiwei Zhan and Yuechuan Pu and Kaiyuan Tan and Ruiling Yang and Xianqi Wang and Tianyi Yan and Jiawei Zhou and Lei Zhang and Jingyang Zhao and Xi Zhou and Chitian Sun and Chenming Wu and Jiong Deng and Hongwei Xie and Ming Lu and Kun Ma and Long Chen and Guang Chen and Hangjun Ye and Bing Wang and Haiyang Sun},
      year={2026},
      eprint={2605.18137},
      archivePrefix={arXiv},
      primaryClass={cs.CV},
      url={https://arxiv.org/abs/2605.18137}, 
}
```

