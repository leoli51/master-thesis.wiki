# Papers Summaries

## "It is just a flu": Assessing the Effect of watch history on YouTube's Pseudoscientific Video Recommendations.

*Papadamou, K., Zannettou, S., Blackburn, J., Cristofaro, E. D., Stringhini, G., & Sirivianos, M. (2022). “It Is Just a Flu”: Assessing the Effect of Watch History on YouTube’s Pseudoscientific Video Recommendations. Proceedings of the International AAAI Conference on Web and Social Media, 16(1), 723-734. https://doi.org/10.1609/icwsm.v16i1.19329*

Notes: requested access to dataset used in the study at https://zenodo.org/records/4769731

**Research questions**:
- RQ1: Can we effectively detect and characterize pseudoscientific content on YouTube?
- RQ2: What is the proportion of pseudoscientific content on the homepage of a YouTube user, in search results, and the video recommendations section of YouTube? How are these proportions affected by the user’s watch history?

**Summary**:
- **Groundtruth dataset**: crowdsourced (Appen) groundtruth dataset. 1,197 science, 1,325 pseudoscience, and 3,212 irrelevant videos. Due to limited agreement scores, 600 videos have been manually annotated by the authors to test the groundtruth dataset quality.
- **Classifier**: Input: snippet, video tags, transcript, 200 top comments. Inputs are embedded using fine-tuned FastText models for each input feature (?). Each input feature is transformed into a 300-dimensional embeddings vector. Model is a four-layer fully connected network with ReLu activations. The layers sizes are: 256, 128, 64, and 32. Thi results in `(1200 (input) + 1 (bias)) * 256 + (256 + 1 (bias)) * 128 + (128 + 1 (bias)) * 64 + (64 + 1 (bias)) * 32 + (32 + 1 (bias)) * 2 (output) = 350754 parameters`. The model is trained with dropout technique. Threshold for pseudoscientific label 0.7 (🤔 in the dataset the pseudoscience videos are 0.3 of the total). Accuracy 0.79, better than BERT based model (same but BERT instead of FastText), SVM, and Random Forest.
- **Analysis of Homepage, Search, and Recommendations**: they study the amount of misinformation videos in these three environments. They use three user profiles with a controlled watch history: a user interested in scientific content, a user interested in pseudoscientific content, and a user with interests in both. Furthermore they also perform the experiments with a non-logged in user and the Data API.

**Findings**:
- YouTube targets specific misinformation topics in its policies: there were less/no misinformation videos related to Covid.
- Watch history affects suggested videos.
- Statistically insignificant difference between results of non-logged in user (browser) and Data API.


## A longitudinal analysis of YouTube’s promotion of conspiracy videos

*Faddoul, M., Chaslot, G., & Farid, H. (2020). A Longitudinal Analysis of YouTube's Promotion of Conspiracy Videos. ArXiv, abs/2003.03318.*

In this paper they deeply explore youtube's watch-next algorithm. Training set available at: https://github.com/youtube-dataset/conspiracy

**Summary**:
- **Recommendation Engine Simulation**: a list of 1080 seed news channels is gathered (see paper to see how). Gather 20 recommendations from the last video uploaded by each seed channel, repeat this process daily from 2018-10 to 2020-02. The top 1000 videos recommended each day are used in the analysis. 
- **Training set for Classifier**: Initial set of 200 videos from "Top 201 Conspiracy Theory Videos on YouTube" book, plus some videos harvested from 4chan, r/conspiracy, r/conspiracyhub, r/healthconspiracy, and a set of 200 random non conspirational videos. Final set: 542 conspirations, 568 non conspirational, manually curated.
- **Classifier**: Inputs: transcript, snippet, top-200 comments, perceived impact of comments (Google's Perspective API). Each input feature is processed independently (different ways) and gets assigned a score. The scores are combined in a final logistic regression layer.
- **Analysis of trends of recommended videos**: Using the classifier they study the videos gathered through the recommendation engine simulation. The results show that Youtube's policies to fight misinformation did actually have an effect on the recommendations.


## YouNICon: YouTube’s CommuNIty of Conspiracy Videos

*Shao Yi Liaw, Fan Huang, Fabricio Benevenuto, Haewoon Kwak, & Jisun An. (2023). YouNICon: YouTube's CommuNIty of Conspiracy Videos (Version V1) [Data set]. Zenodo. https://doi.org/10.5281/zenodo.7539706*

Annotated dataset of conspiracy videos available at: https://zenodo.org/records/7539706

**Summary**:
YOUNICON is a curated dataset of YouTube videos from channels identified as producing conspiracy content by Recfluence. The final result is a set of 3161 videos manually labeled with the positive class (conspiracy theory). The authors downloaded a list of channels (n=1912) with the 'conspiracy' label from the recfluence website. Then they collected the metadata for all videos of these channels with english transcripts, filtering out videos with partial metadata, finally obtaining 596967 videos. They send a first batch of 2200 to be labeled by crowdworkers (Amazon MTurk), then with this first result they finetune a BERT model and assign pseudo labels to all the videos in the dataset. Then they manually label another 1000 videos, pseudo labeled as conspiracy, to obtain a final set of 3161 manually labeled videos.


## A Taxonomy of Online Harm and MLLMs (GPT-4-Turbo) as Alternative Annotators

*Jo, C. W., Wesołowska, M., & Wojcieszak, M. (2024, September 2). Harmful YouTube Video Detection: A Taxonomy of Online Harm and MLLMs  (GPT-4-Turbo) as Alternative Annotators. https://doi.org/10.31219/osf.io/2dn8s*

**Summary**:
- **Defining harmful content**: They identify six categories of harmful content, an item could present multiple harm categories at the same time. **Information harms** is one of these categories, conspiracy theories is one of its subacategories.
- **Dataset**: They build a dataset leveraging three approaches: 1. Keyword-based approach: (keywords n=169) retrieve 50-500 search results per keyword with recency and relevance filters (7:3 ratio). 2. Channel based approach: identify harmful channels (n=100). 3. External dataset integration: YouNiCon and others. For each video 15 image frames (random sample) and 1 thumbnail. Videos where classified by a) GPT-4 Turbo b) Crowdworkers (MTurk) c) domain experts.

**Overlap with our work?**:
The focus of their work is to measure the performance of MLLMs (GPT 4 Turbo) as alternative annotators for harmful content online. They only focus on GPT 4 Turbo. They focus on multiple harm categories, of which conspiracy theories is only a subcategory of information harms. The focus of our work is different: first, we test different, open source models, second we exploit the model to perform an analysis similar to the one in "A longitudinal analysis of YouTube’s promotion of conspiracy videos".


## Correcting misinformation on social media with a  large language model

*Zhou, X., Sharma, A., Zhang, A. X., & Althoff, T. (2024, March 17). Correcting misinformation on social media with a large language model. arXiv.org. https://arxiv.org/abs/2403.11169*

**Summary**:
TODO: fill in