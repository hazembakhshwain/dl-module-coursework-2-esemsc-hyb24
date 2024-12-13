# Coursework 1 - References

	1.	U-Net Architecture: Ronneberger, O., Fischer, P., & Brox, T. (2015). “U-Net: Convolutional Networks for Biomedical Image Segmentation.” [https://arxiv.org/abs/1505.04597]
	2.	Attention U-Net: Oktay, O., Schlemper, J., et al. (2018). “Attention U-Net: Learning Where to Look for the Pancreas.” [https://arxiv.org/abs/1804.03999], [https://www.kaggle.com/code/truthisneverlinear/attention-u-net-pytorch]
	3.	Deep Learning Course Materials: Key concepts, loss functions, and training strategies were taken from the Deep Learning course.
	4.	GitHub Copilot: Provided significant assistance in generating code comments and refining code structure for readability and maintainability.
	5.	ChatGPT Assistance: Helped structure the document neatly, design plots, implement file-saving/loading mechanisms, and provided insights into Attention U-Nets. A detailed record of this collaboration can be found at:
	•	Document Structuring and Implementation: [https://chatgpt.com/share/6752b23d-a71c-8003-97a9-2ad73f9636cd]
	•	Discussion on Attention U-Nets: [https://chatgpt.com/share/6752c6ea-4aac-8003-ad52-285cd1d741fd]


---
    started reading this paper in the hopes of seeing if i could gain anything, but couldt before the deadline
    6.  RatUNet: residual U-Net based on attention mechanism for image denoising [https://peerj.com/articles/cs-970/?gad_source=2&gclid=EAIaIQobChMI0YDq9dySigMVZPF5BB1wryRZEAAYASAAEgK8JfD_BwE#]


Added References

	7.	Transformer Architecture:
Vaswani, A., Shazeer, N., Parmar, N., et al. (2017). “Attention Is All You Need.”
[https://arxiv.org/abs/1706.03762]
This paper introduced the Transformer architecture, which served as the foundation for building the attention-based models in this project.
	8.	Conv-Transformer Hybrid Architectures:
Wu, H., Xie, E., et al. (2021). “Cvt: Introducing convolutions to vision transformers.”
[https://arxiv.org/abs/2103.15808]
Inspired the hybrid approach combining convolutional layers for local pattern extraction with global attention mechanisms.
Leveraged Pandas’ built-in plotting capabilities to visualize data distributions and relationships in a clean and efficient manner.
[https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.plot.html]
[https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.hist.html]
	13.	Positional Encoding:
Inspired by the implementation and explanations from “The Annotated Transformer” by Harvard NLP.
[http://nlp.seas.harvard.edu/2018/04/03/attention.html]
Additionally, “Rethinking Positional Encoding in Language Pre-training” (Guo et al., 2022) [https://arxiv.org/abs/2203.05556] was explored for its insights into advanced positional encoding strategies. Although promising, it was found to be unsuitable for our use case due to its complexity and focus on language models.