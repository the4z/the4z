![the4z · Robotics, control and digital signal processing](header.svg)

What happens when a robot loses position fixes mid-turn, a motor hits its limit, or two frequencies overlap? These four Python studies explore where familiar algorithms work and where they break down.

| Experiment | A result worth checking |
| :--- | :--- |
| [**Terrain Search**](https://github.com/the4z/terrain-search) · Planning | At 18% wall probability, A* averaged **330** expansions against **1,628** for Dijkstra, with matching route costs. |
| [**Innovation Gate**](https://github.com/the4z/innovation-gate) · Tracking | Resetting after four rejections cut mean position RMSE from **10.57 m to 0.87 m** at 8% contamination. |
| [**Wheel Loop**](https://github.com/the4z/wheel-loop) · Control | After a 2 s overload, faster anti-windup reduced integrated error in **253 of 256** pairs and increased undershoot in all 256. |
| [**Tone Bench**](https://github.com/the4z/tone-bench) · Signal processing | At 20 dB, a neighbor 4 Hz away raised the padded estimator's mean error from **0.016 Hz to 1.007 Hz**. |

### Reproduce a result

Each repository includes the simulator, raw trials, paired bootstrap intervals, tests and an offline data explorer. Start with [the tracking report](https://github.com/the4z/innovation-gate/blob/main/REPORT.md) and replay seed 27 to inspect a large disagreement between two filters.

**Tiếng Việt** · Mỗi dự án có tóm tắt tiếng Việt trong README. Tải mã nguồn và mở `explore.html` để xem biểu đồ tương tác ngoại tuyến.

<sub>Built with Python and NumPy, with AI assistance. All results come from simulations.</sub>
