# 注释  
(2026/12/5 10:35:25)

“a Geometry guided weakly supervised self Distillation framework that uses teacher-student learning with Field-of-View (FoV)based masking to enhance local feature learning for robust cross-view localization.” ([Tong 等, 2025, p. 1](zotero://select/library/items/X52JMQ2T)) ([pdf](zotero://open-pdf/library/items/LQF68NPY?page=1&annotation=7U4I6JJP)) 论文核心贡献

“FoV-based masking” ([Tong 等, 2025, p. 1](zotero://select/library/items/X52JMQ2T)) ([pdf](zotero://open-pdf/library/items/LQF68NPY?page=1&annotation=QFNBCKPW))

“the student focuses on key features like lane lines and ignores textureless regions” ([Tong 等, 2025, p. 1](zotero://select/library/items/X52JMQ2T)) ([pdf](zotero://open-pdf/library/items/LQF68NPY?page=1&annotation=7ZQCPAG4)) 学生模型对于特征学习的关注重点

“However, obtaining such annotations at scale is costly” ([Tong 等, 2025, p. 1](zotero://select/library/items/X52JMQ2T)) ([pdf](zotero://open-pdf/library/items/LQF68NPY?page=1&annotation=BWTUS832)) 现有的数据集获得注释存在的问题，成本较大

“these methods often suffer significant performance degradation in the cross-area setting” ([Tong 等, 2025, p. 1](zotero://select/library/items/X52JMQ2T)) ([pdf](zotero://open-pdf/library/items/LQF68NPY?page=1&annotation=CBFMU6YK)) 现有方法在跨视图的情况下表现不佳

“collecting noisy ground truth remains accessible” ([Tong 等, 2025, p. 1](zotero://select/library/items/X52JMQ2T)) ([pdf](zotero://open-pdf/library/items/LQF68NPY?page=1&annotation=WBV789A6)) 提出的方法在数据获取方面的可行性

“This work aims to learn discriminative local features that generalize well in different areas using only ground-satellite image pairs.” ([Tong 等, 2025, p. 2](zotero://select/library/items/X52JMQ2T)) ([pdf](zotero://open-pdf/library/items/LQF68NPY?page=2&annotation=U73CSQKM))

“FoV-based masking ensures that the query image always includes a useful portion of the scene,” ([Tong 等, 2025, p. 2](zotero://select/library/items/X52JMQ2T)) ([pdf](zotero://open-pdf/library/items/LQF68NPY?page=2&annotation=KMPHK2W5)) 本文所使用到的掩码的作用

“the teacher model takes the full panoramas as input, while the student model uses the FoV-based masked counterparts.” ([Tong 等, 2025, p. 2](zotero://select/library/items/X52JMQ2T)) ([pdf](zotero://open-pdf/library/items/LQF68NPY?page=2&annotation=L8WPYTW4))

“we update the teacher model’s weights by incorporating the student’s weights through a moving average,” ([Tong 等, 2025, p. 2](zotero://select/library/items/X52JMQ2T)) ([pdf](zotero://open-pdf/library/items/LQF68NPY?page=2&annotation=E5BF6R28)) 学生模型反馈教师模型达成更好的训练目标

“using predictions from a previously trained model as target values for subsequent retraining cycles” ([Tong 等, 2025, p. 3](zotero://select/library/items/X52JMQ2T)) ([pdf](zotero://open-pdf/library/items/LQF68NPY?page=3&annotation=ZGXJ9UC2)) 自蒸馏的核心思想

“[22], thereby enabling the model to progressively distill and refine its own knowledge representation.” ([Tong 等, 2025, p. 3](zotero://select/library/items/X52JMQ2T)) ([pdf](zotero://open-pdf/library/items/LQF68NPY?page=3&annotation=B65WUTCJ))

“identify discriminative local features” ([Tong 等, 2025, p. 3](zotero://select/library/items/X52JMQ2T)) ([pdf](zotero://open-pdf/library/items/LQF68NPY?page=3&annotation=6X22EW8S)) 克服鲁棒性的关键

“A key design in GeoDistill is that the teacher and student will receive different inputs, forcing them to extract distinct features for localization.” ([Tong 等, 2025, p. 4](zotero://select/library/items/X52JMQ2T)) ([pdf](zotero://open-pdf/library/items/LQF68NPY?page=4&annotation=ZRG7CHBL))

“This forces the student to move beyond reliance on the global scene structure and instead mine for robust, discriminative local features for accurate localization.” ([Tong 等, 2025, p. 4](zotero://select/library/items/X52JMQ2T)) ([pdf](zotero://open-pdf/library/items/LQF68NPY?page=4&annotation=JLSQE8MN))

“sharpening both heatmaps before calculating the distillation loss” ([Tong 等, 2025, p. 4](zotero://select/library/items/X52JMQ2T)) ([pdf](zotero://open-pdf/library/items/LQF68NPY?page=4&annotation=345RNPJ3))