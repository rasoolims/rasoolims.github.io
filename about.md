---
layout: default
title: About
permalink: /about/
---

<div class="profile">
<style>
  .profile .profile-top {
    position: relative;
    display: flex;
    justify-content: center;
    align-items: flex-start;
    width: 100%;
    min-height: 45px;
  }

  .profile .profile-top .besm {
    display: block;
    width: 50px;
    height: auto;
    margin: 0 auto;
  }

  .profile .profile-top .palestine {
    position: absolute;
    top: 0;
    right: 0;
    width: 45px; /* smaller than 60px */
    height: auto;
  }

  .profile .profile-photo {
    display: block;
    width: 360px; /* bigger than 140px */
    height: auto;
    margin: 0 0 15px; /* left-aligned */
  }
</style>

<div class="profile">
  <p class="profile-top">
    <img class="besm" width="50" height="15" src="/files/saqeb.ir-besm-emam.jpg" alt="">
    <img class="palestine" width="45" height="45" src="/files/will-free-palestine.png" alt="Free Palestine">
  </p>

  <img class="profile-photo" src="/files/3.jpg" alt="Mohammad Sadegh Rasooli">
</div>

<p class="profile-name">Mohammad Sadegh Rasooli</p>
<p class="affil">Staff AI Research Scientist, <a href="https://about.meta.com/realitylabs/">Meta Reality Labs</a></p>
<p class="affil">Former principal applied scientist, <a href="https://www.microsoft.com/en-us/research/">Speech and Language Group at Microsoft, Mountain View, CA</a></p>
<p class="affil">Former postdoctoral researcher, <a href="https://www.cis.upenn.edu/">University of Pennsylvania</a></p>
<p class="affil">Former research scientist, <a href="https://research.fb.com">Facebook AI</a></p>
<p class="affil">PhD in Computer Science, <a href="http://www.cs.columbia.edu/">Columbia University</a></p>
<p class="affil">rasooli-at-meta.[com]</p>
<p class="affil"><a class="cv-link" href="/files/CV_SHORT.pdf">CV</a> (Updated: December 2026)</p>

<p class="profile-links">
<a href="https://rasoolims.github.io/delsharm/"><img width="80" height="40" src="/files/adsBlog.png" alt="Blog"></a>
<a href="https://www.linkedin.com/in/rasoolims"><img width="40" height="40" src="/files/Linkedin-Logo.png" alt="LinkedIn"></a>
<a href="https://github.com/rasoolims"><img width="40" height="40" src="/files/github.png" alt="GitHub"></a>
</p>
</div>

<hr>

<h2 class="section-title">Publications</h2>
<ul class="pub-list">

<li><p><b>Streaming Contextual Biasing for On-Device Speech LLMs</b><br>
<b>Mohammad Sadegh Rasooli</b>, <a class="coauthor" href="https://chaoweihuang.github.io/">Chao-Wei Huang</a>, and <a class="coauthor" href="https://people.csail.mit.edu/swshon/">Suwon Shon</a>.<br>
<em>Preprint, 2026.</em><br>
<span class="pub-links"><small><a href="#bias26_abstract" onclick="return togglePanel('bias26_abstract');">[abstract]</a></small> <small><a href="#bias26_text" onclick="return togglePanel('bias26_text');">[bibtex]</a></small></span></p>

<div id="bias26_text" class="panel" hidden>
<pre class="bibtex">
@misc{rasooli2026streaming,
  title={Streaming Contextual Biasing for On-Device Speech LLMs},
  author={Mohammad Sadegh Rasooli and Chao-Wei Huang and Suwon Shon},
  year={2026},
  note={Preprint}
}
</pre>
</div>

<div id="bias26_abstract" class="panel" hidden>
<p class="abstract">Prompt-based contextual biasing, which gives a speech large language model (speech LLM) a list of relevant names in its prompt, improves automatic speech recognition, but current models are too large and too slow with long lists for devices such as wearables. We bring prompt-based biasing to a small streaming speech LLM through two parallel efforts. For accuracy, biasing supervised fine-tuning (SFT) on lists that mix true entities with many distractors is followed by biasing-aware reinforcement learning (RL) that rewards the right list entries and penalizes wrong ones. For efficiency, batch-shared lists let training utterances share one list, masked list attention exposes the list to only a few decoder layers, and a train-free per-step top-k retrieval keeps only the best-matching entries visible at each step. With 1000-entry lists, the model reduces word error rate (WER) by 10% on six public test sets, with 69% fewer entity-word errors, and by 46% on non-public test sets with each user's contact list, all relative to non-biasing baselines. On device with 4-bit weights, top-k retrieval makes each decoding step 1.9x faster than attending to the whole list, and without a list, the model stays within 0.2 WER points of a model trained without lists.</p>
</div>
</li>

<li><p><b>Skimming for Extremely Long-form Audio</b><br>
<a class="coauthor" href="https://lti.cmu.edu/people/students/choi-kwanghee.html">Kwanghee Choi</a>, <a class="coauthor" href="https://people.csail.mit.edu/swshon/">Suwon Shon</a>, <a class="coauthor" href="https://chaoweihuang.github.io/">Chao-Wei Huang</a>, <b>Mohammad Sadegh Rasooli</b>, Sangeeta Srivastava, Saurabh Adya, <a class="coauthor" href="https://www.cs.utexas.edu/~harwath/">David Harwath</a>, and <a class="coauthor" href="https://www.linkedin.com/in/ming-sun-67427728">Ming Sun</a>.<br>
<em>In preparation.</em><br>
<span class="pub-links"><small><a href="#skim_abstract" onclick="return togglePanel('skim_abstract');">[abstract]</a></small> <small><a href="#skim_text" onclick="return togglePanel('skim_text');">[bibtex]</a></small></span></p>

<div id="skim_text" class="panel" hidden>
<pre class="bibtex">
@misc{choi2027skimming,
  title={Skimming for Extremely Long-form Audio},
  author={Kwanghee Choi and Suwon Shon and Chao-Wei Huang and Mohammad Sadegh Rasooli and Sangeeta Srivastava and Saurabh Adya and David Harwath and Ming Sun},
  note={In preparation},
  year={2027}
}
</pre>
</div>

<div id="skim_abstract" class="panel" hidden>
<p class="abstract">Hearing is continuous. Throughout the day, we experience an unbroken acoustic stream and make sense of it as a list of activities. Current systems, whether cascades of an audio captioner and a text LLM or end-to-end audio language models, struggle with such long contexts while spending heavy compute on every second of the audio. We hypothesize that part of the difficulty lies in attending to all of the audio equally, whereas humans skim and focus only on what sounds worth it. We therefore explore a hierarchical approach: a lightweight skim model first skims the audio to choose a few useful clips, and a downstream state-of-the-art system then listens carefully to those clips only. Using the <span style="font-variant: small-caps;">Logbook</span> benchmark, we compare two skimming strategies, boundary detection-based and learning-based. We find that learning-based skimming not only reduces compute, but can also improve event segmentation and description quality over listening to the whole audio. Further, the chosen clips are largely system-agnostic, such that they transfer across downstream systems without retraining.</p>
</div>
</li>

<li><p><b><a href="https://arxiv.org/abs/2610.07338">Logbook: Extremely Long-form Audio Event Understanding</a></b><br>
<a class="coauthor" href="https://lti.cmu.edu/people/students/choi-kwanghee.html">Kwanghee Choi</a>, <a class="coauthor" href="https://people.csail.mit.edu/swshon/">Suwon Shon</a>, <a class="coauthor" href="https://serdyuk.cc/">Dmitriy Serdyuk</a>, Guitang Lan, <a class="coauthor" href="https://chaoweihuang.github.io/">Chao-Wei Huang</a>, <b>Mohammad Sadegh Rasooli</b>, Sangeeta Srivastava, Zhaojiang Lin, Saurabh Adya, and <a class="coauthor" href="https://www.linkedin.com/in/ming-sun-67427728">Ming Sun</a>.<br>
<em>arXiv:2610.07338, 2026. Submitted to ICASSP 2027.</em><br>
<span class="pub-links"><small><a href="#logbook_abstract" onclick="return togglePanel('logbook_abstract');">[abstract]</a></small> <small><a href="#logbook_text" onclick="return togglePanel('logbook_text');">[bibtex]</a></small></span></p>

<div id="logbook_text" class="panel" hidden>
<pre class="bibtex">
@misc{choi2026logbook,
  title={Logbook: Extremely Long-form Audio Event Understanding},
  author={Kwanghee Choi and Suwon Shon and Dmitriy Serdyuk and Guitang Lan and Chao-Wei Huang and Mohammad Sadegh Rasooli and Sangeeta Srivastava and Zhaojiang Lin and Saurabh Adya and Ming Sun},
  year={2026},
  eprint={2610.07338},
  archivePrefix={arXiv},
  url={https://arxiv.org/abs/2610.07338},
  note={Submitted to ICASSP 2027}
}
</pre>
</div>

<div id="logbook_abstract" class="panel" hidden>
<p class="abstract">Audio benchmarks are built around short, pre-segmented clips, limiting model design to brief inputs or fixed vocabularies. To close this gap, we introduce Logbook, a benchmark for hour-scale audio understanding, with recordings ranging from ten minutes to six days. Given a continuous audio recording and an event label vocabulary, a system must predict a gap-free segmentation with an event label and a description per segment. We compare 52 systems, end-to-end and cascaded, and ablate fine-tuning, context length, and reasoning budget. We find the task tractable, though the best systems remain below the human reference. Also, over-segmentation is pervasive, and fine-tuning partially mitigates it. Finally, end-to-end systems are often better than cascaded systems, but degrade with longer context.</p>
</div>
</li>


<li><p><b><a href="https://aclanthology.org/2025.findings-acl.125/">Failing Forward: Improving Generative Error Correction for ASR with Synthetic Data and Retrieval Augmentation</a></b><br>
<a class="coauthor" href="https://sreyan88.github.io/">Sreyan Ghosh</a>, <b>Mohammad Sadegh Rasooli</b>, Michael Levit, <a class="coauthor" href="https://peidong-wang.github.io/">Peidong Wang</a>, Jian Xue, <a class="coauthor" href="https://www.cs.umd.edu/~dm/">Dinesh Manocha</a>, and <a class="coauthor" href="https://www.microsoft.com/en-us/research/people/jinyli/">Jinyu Li</a>.<br>
<em>Findings of ACL 2025.</em><br>
<span class="pub-links"><small><a href="#gosh_abstract" onclick="return togglePanel('gosh_abstract');">[abstract]</a></small> <small><a href="#gosh_text" onclick="return togglePanel('gosh_text');">[bibtex]</a></small></span></p>

<div id="gosh_text" class="panel" hidden>
<pre class="bibtex">
@inproceedings{ghosh-etal-2025-failing,
    title = "Failing Forward: Improving Generative Error Correction for {ASR} with Synthetic Data and Retrieval Augmentation",
    author = "Ghosh, Sreyan  and
      Rasooli, Mohammad Sadegh  and
      Levit, Michael  and
      Wang, Peidong  and
      Xue, Jian  and
      Manocha, Dinesh  and
      Li, Jinyu",
    booktitle = "Findings of the Association for Computational Linguistics: ACL 2025",
    month = jul,
    year = "2025",
    address = "Vienna, Austria",
    publisher = "Association for Computational Linguistics",
    url = "https://aclanthology.org/2025.findings-acl.125/",
}
</pre>
</div>

<div id="gosh_abstract" class="panel" hidden>
<p class="abstract">Generative Error Correction (GEC) has emerged as a powerful post-processing method to enhance the performance of Automatic Speech Recognition (ASR) systems. However, we show that GEC models struggle to generalize beyond the specific types of errors encountered during training, limiting their ability to correct new, unseen errors at test time, particularly in out-of-domain (OOD) scenarios. This phenomenon amplifies with named entities (NEs), where, in addition to insufficient contextual information or knowledge about the NEs, novel NEs keep emerging. To address these issues, we propose DARAG (Data- and Retrieval-Augmented Generative Error Correction), a novel approach designed to improve GEC for ASR in in-domain (ID) and OOD scenarios. We augment the GEC training dataset with synthetic data generated by prompting LLMs and text-to-speech models, thereby simulating additional errors from which the model can learn. For OOD scenarios, we simulate test-time errors from new domains similarly and in an unsupervised fashion. Additionally, to better handle named entities, we introduce retrieval-augmented correction by augmenting the input with entities retrieved from a database. Our approach is simple, scalable, and both domain- and language-agnostic. We experiment on multiple datasets and settings, showing that DARAG outperforms all our baselines, achieving 8%&ndash;30% relative WER improvements in ID and 10%&ndash;33% improvements in OOD settings.</p>
</div>
</li>

<li><p><b><a href="https://arxiv.org/pdf/2305.17304">External Language Model Integration for Factorized Neural Transducers</a></b><br>
Michael Levit, Sarangarajan Parthasarathy, Cem Aksoylar, <b>Mohammad Sadegh Rasooli</b>, and Shuangyu Chang.<br>
<em>arXiv:2305.17304, 2023.</em><br>
<span class="pub-links"><small><a href="#levit_abstract" onclick="return togglePanel('levit_abstract');">[abstract]</a></small> <small><a href="#levit_text" onclick="return togglePanel('levit_text');">[bibtex]</a></small></span></p>

<div id="levit_text" class="panel" hidden>
<pre class="bibtex">
@misc{levit2023external,
      title={External Language Model Integration for Factorized Neural Transducers},
      author={Michael Levit and Sarangarajan Parthasarathy and Cem Aksoylar and Mohammad Sadegh Rasooli and Shuangyu Chang},
      year={2023},
      eprint={2305.17304},
      archivePrefix={arXiv},
      primaryClass={cs.CL}
}
</pre>
</div>

<div id="levit_abstract" class="panel" hidden>
<p class="abstract">We propose an adaptation method for factorized neural transducers (FNT) with external language models. We demonstrate that both neural and n-gram external LMs add significantly more value when linearly interpolated with predictor output compared to shallow fusion, thus confirming that FNT forces the predictor to act like regular language models. Further, we propose a method to integrate class-based n-gram language models into FNT framework resulting in accuracy gains similar to a hybrid setup. We show average gains of 18% WERR with lexical adaptation across various scenarios and additive gains of up to 60% WERR in one entity-rich scenario through a combination of class-based n-gram and neural LMs.</p>
</div>
</li>

<li><p><b><a href="https://arxiv.org/abs/2209.14500">Bidirectional Language Models Are Also Few-shot Learners</a></b><br>
<a class="coauthor" href="https://ajayp.app/">Ajay Patel</a>, <a class="coauthor" href="https://manestay.github.io/">Bryan Li</a>, <b>Mohammad Sadegh Rasooli</b>, <a class="coauthor" href="https://research.google/people/107364/">Noah Constant</a>, <a class="coauthor" href="https://colinraffel.com/">Colin Raffel</a>, and <a class="coauthor" href="https://www.cis.upenn.edu/~ccb/">Chris Callison-Burch</a>.<br>
<em>ICLR 2023.</em><br>
<span class="pub-links"><small><a href="#ajp_abstract" onclick="return togglePanel('ajp_abstract');">[abstract]</a></small> <small><a href="#ajp_text" onclick="return togglePanel('ajp_text');">[bibtex]</a></small></span></p>

<div id="ajp_text" class="panel" hidden>
<pre class="bibtex">
@inproceedings{Patel2022BidirectionalLM,
  title={Bidirectional Language Models Are Also Few-shot Learners},
  author={Ajay Patel and Bryan Li and Mohammad Sadegh Rasooli and Noah Constant and Colin Raffel and Chris Callison-Burch},
  booktitle={The Eleventh International Conference on Learning Representations},
  year={2023}
}
</pre>
</div>

<div id="ajp_abstract" class="panel" hidden>
<p class="abstract">Large language models such as GPT-3 (Brown et al., 2020) can perform arbitrary tasks without undergoing fine-tuning after being prompted with only a few labeled examples. An arbitrary task can be reformulated as a natural language prompt, and a language model can be asked to generate the completion, indirectly performing the task in a paradigm known as prompt-based learning. To date, emergent prompt-based learning capabilities have mainly been demonstrated for unidirectional language models. However, bidirectional language models pre-trained on denoising objectives such as masked language modeling produce stronger learned representations for transfer learning. This motivates the possibility of prompting bidirectional models, but their pre-training objectives have made them largely incompatible with the existing prompting paradigm. We present SAP (Sequential Autoregressive Prompting), a technique that enables the prompting of bidirectional models. Utilizing the machine translation task as a case study, we prompt the bidirectional mT5 model (Xue et al., 2021) with SAP and demonstrate its few-shot and zero-shot translations outperform the few-shot translations of unidirectional models like GPT-3 and XGLM (Lin et al., 2021), despite mT5's approximately 50% fewer parameters. We further show SAP is effective on question answering and summarization. For the first time, our results demonstrate prompt-based learning is an emergent property of a broader class of language models, rather than only unidirectional models.</p>
</div>
</li>

<li><p><b><a href="https://aclanthology.org/2023.loresmt-1.2.pdf">Multilingual Bidirectional Unsupervised Translation Through Multilingual Finetuning and Back-Translation</a></b><br>
<a class="coauthor" href="https://manestay.github.io/">Bryan Li</a>, <b>Mohammad Sadegh Rasooli</b>, <a class="coauthor" href="https://ajayp.app/">Ajay Patel</a>, and <a class="coauthor" href="https://www.cis.upenn.edu/~ccb/">Chris Callison-Burch</a>.<br>
<em>LoResMT, pp. 16&ndash;31, 2023.</em><br>
<span class="pub-links"><small><a href="#blt_abstract" onclick="return togglePanel('blt_abstract');">[abstract]</a></small> <small><a href="#blt_text" onclick="return togglePanel('blt_text');">[bibtex]</a></small></span></p>

<div id="blt_text" class="panel" hidden>
<pre class="bibtex">
@article{li2022multilingual,
  title={Multilingual Bidirectional Unsupervised Translation Through Multilingual Finetuning and Back-Translation},
  author={Li, Bryan and Patel, Ajay and Callison-Burch, Chris and Rasooli, Mohammad Sadegh},
  journal={arXiv preprint arXiv:2209.02821},
  year={2022}
}
</pre>
</div>

<div id="blt_abstract" class="panel" hidden>
<p class="abstract">We propose a two-stage training approach for developing a single NMT model to translate unseen languages both to and from English. For the first stage, we initialize an encoder-decoder model to pretrained XLM-R and RoBERTa weights, then perform multilingual fine-tuning on parallel data in 25 languages to English. We find this model can generalize to zero-shot translations on unseen languages. For the second stage, we leverage this generalization ability to generate synthetic parallel data from monolingual datasets, then train with successive rounds of back-translation. The final model extends to the English-to-Many direction, while retaining Many-to-English performance. We term our approach EcXTra (English-centric Crosslingual (X) Transfer). Our approach sequentially leverages auxiliary parallel data and monolingual data, and is conceptually simple, only using a standard cross-entropy objective in both stages. The final EcXTra model is evaluated on unsupervised NMT on 8 low-resource languages achieving a new state-of-the-art for English-to-Kazakh (22.3 &gt; 10.4 BLEU), and competitive performance for the other 15 translation directions.</p>
</div>
</li>

<li><p><b><a href="https://aclanthology.org/2022.lrec-1.766">The Persian Dependency Treebank Made Universal</a></b><br>
<b>Mohammad Sadegh Rasooli</b>, <a class="coauthor" href="https://scholar.google.com/citations?user=4E3yJpgAAAAJ&amp;hl=en">Pegah Safari</a>, <a class="coauthor" href="https://profile.shirazu.ac.ir/en/~molodi">Amirsaeid Moloodi</a>, and Alireza Nourian.<br>
<em>LREC 2022.</em><br>
<span class="pub-links"><small><a href="#depuniv_abstract" onclick="return togglePanel('depuniv_abstract');">[abstract]</a></small> <small><a href="#depuniv_text" onclick="return togglePanel('depuniv_text');">[bibtex]</a></small> <small><a href="https://github.com/phsfr/UD_Persian-PerDT">[code+data]</a></small> <small><a href="https://www.lrec-conf.org/proceedings/lrec2022/media/posters/114.mp4">[video]</a></small></span></p>

<div id="depuniv_text" class="panel" hidden>
<pre class="bibtex">
@inproceedings{rasooli-etal-2022-persian,
    title = "The {P}ersian Dependency Treebank Made Universal",
    author = "Rasooli, Mohammad Sadegh  and
      Safari, Pegah  and
      Moloodi, Amirsaeid  and
      Nourian, Alireza",
    booktitle = "Proceedings of the Thirteenth Language Resources and Evaluation Conference",
    month = jun,
    year = "2022",
    address = "Marseille, France",
    publisher = "European Language Resources Association",
    url = "https://aclanthology.org/2022.lrec-1.766",
    pages = "7078--7087",
}
</pre>
</div>

<div id="depuniv_abstract" class="panel" hidden>
<p class="abstract">We describe an automatic method for converting the Persian Dependency Treebank (Rasooli et al, 2013) to Universal Dependencies. This treebank contains 29107 sentences. Our experiments along with manual linguistic analysis show that our data is more compatible with Universal Dependencies than the Uppsala Persian Universal Dependency Treebank (Seraji et al., 2016), and is larger in size and more diverse in vocabulary. Our data brings in a labeled attachment F-score of 85.2 in supervised parsing. Our delexicalized Persian-to-English parser transfer experiments show that a parsing model trained on our data is ~2% absolutely more accurate than that of Seraji et al. (2016) in terms of labeled attachment score.</p>
</div>
</li>

<li><p><b><a href="https://aclanthology.org/2021.emnlp-main.124.pdf">&ldquo;Wikily&rdquo; Supervised Neural Translation Tailored to Cross-Lingual Tasks</a></b><br>
<b>Mohammad Sadegh Rasooli</b>, <a class="coauthor" href="https://www.cis.upenn.edu/~ccb/">Chris Callison-Burch</a>, and <a class="coauthor" href="https://derrywijaya.github.io/">Derry Tanti Wijaya</a>.<br>
<em>EMNLP 2021.</em><br>
<span class="pub-links"><small><a href="#wikily_abstract" onclick="return togglePanel('wikily_abstract');">[abstract]</a></small> <small><a href="#wikily_text" onclick="return togglePanel('wikily_text');">[bibtex]</a></small> <small><a href="https://github.com/rasoolims/ImageTranslate">[code]</a></small></span></p>

<div id="wikily_text" class="panel" hidden>
<pre class="bibtex">
@inproceedings{rasooli-etal-2021-wikily,
    title = "{``}Wikily{''} Supervised Neural Translation Tailored to Cross-Lingual Tasks",
    author = "Rasooli, Mohammad Sadegh  and
      Callison-Burch, Chris  and
      Wijaya, Derry Tanti",
    booktitle = "Proceedings of the 2021 Conference on Empirical Methods in Natural Language Processing",
    month = nov,
    year = "2021",
    address = "Online and Punta Cana, Dominican Republic",
    publisher = "Association for Computational Linguistics",
    url = "https://aclanthology.org/2021.emnlp-main.124",
    doi = "10.18653/v1/2021.emnlp-main.124",
    pages = "1655--1670",
}
</pre>
</div>

<div id="wikily_abstract" class="panel" hidden>
<p class="abstract">We present a simple but effective approach for leveraging Wikipedia for neural machine translation as well as cross-lingual tasks of image captioning and dependency parsing without using any direct supervision from external parallel data or supervised models in the target language. We show that first sentences and titles of linked Wikipedia pages, as well as cross-lingual image captions, are strong signals for a seed parallel data to extract bilingual dictionaries and cross-lingual word embeddings for mining parallel text from Wikipedia. Our final model achieves high BLEU scores that are close to or sometimes higher than strong <i>supervised</i> baselines in low-resource languages; e.g. supervised BLEU of 4.0 versus 12.1 from our model in English-to-Kazakh. Moreover, we tailor our <i>wikily</i> translation models to unsupervised image captioning, and cross-lingual dependency parser transfer. In image captioning, we train a multi-tasking machine translation and image captioning pipeline for Arabic and English from which the Arabic training data is a <i>wikily</i> translation of the English captioning data. Our captioning results on Arabic are slightly <i>better</i> than that of its supervised model. In dependency parsing, we translate a large amount of monolingual text, and use it as an artificial training data in an <i>annotation projection</i> framework. We show that our model outperforms recent work on cross-lingual transfer of dependency parsers.</p>
</div>
</li>

<li><p><b><a href="https://aclanthology.org/2021.naacl-main.21">Cultural and Geographical Influences on Image Translatability of Words across Languages</a></b><br>
Nikzad Khani, <a class="coauthor" href="https://scholar.google.com/citations?user=zVVOgPEAAAAJ&amp;hl=en">Isidora Chara Tourni</a>, <b>Mohammad Sadegh Rasooli</b>, <a class="coauthor" href="https://www.cis.upenn.edu/~ccb/">Chris Callison-Burch</a>, and <a class="coauthor" href="https://derrywijaya.github.io/">Derry Tanti Wijaya</a>.<br>
<em>NAACL 2021.</em><br>
<span class="pub-links"><small><a href="#image_trans_abstract" onclick="return togglePanel('image_trans_abstract');">[abstract]</a></small></span></p>

<div id="image_trans_abstract" class="panel" hidden>
<p class="abstract">Neural Machine Translation (NMT) models have been observed to produce poor translations when there are few/no parallel sentences to train the models. In the absence of parallel data, several approaches have turned to the use of images to learn translations. Since images of words, e.g., <i>horse</i> may be unchanged across languages, translations can be identified via images associated with words in different languages that have a high degree of visual similarity. However, translating via images has been shown to improve upon text-only models only marginally. To better understand <i>when</i> images are useful for translation, we study <i>image translatability</i> of words, which we define as the translatability of words via images, by measuring intra- and inter-cluster similarities of image representations of words that are translations of each other. We find that images of words are not always invariant across languages, and that language pairs with shared culture, meaning having either a common language family, ethnicity or religion, have improved image translatability (i.e., have more similar images for similar words) compared to its converse, regardless of their geographic proximity. In addition, in line with previous works that show images help more in translating concrete words, we found that concrete words have improved image translatability compared to abstract ones.</p>
</div>
</li>

<li><p><b><a href="https://arxiv.org/abs/2012.06154">ParsiNLU: A Suite of Language Understanding Challenges for Persian</a></b><br>
<a class="coauthor" href="https://danielkhashabi.com/">Daniel Khashabi</a>, <a class="coauthor" href="https://armancohan.com/">Arman Cohan</a>, Siamak Shakeri, <a class="coauthor" href="https://phosseini.github.io/">Pedram Hosseini</a>, <a class="coauthor" href="https://pouyapez.github.io/">Pouya Pezeshkpour</a>, <a class="coauthor" href="https://www.malihealikhani.com/">Malihe Alikhani</a>, <a class="coauthor" href="https://megagon.ai/our-team/moin-aminnaseri/">Moin Aminnaseri</a>, Marzieh Bitaab, <a class="coauthor" href="https://fabrahman.github.io/">Faeze Brahman</a>, Sarik Ghazarian, Mozhdeh Gheini, Arman Kabiri, <a class="coauthor" href="https://ch.linkedin.com/in/rabeeh-karimi-3a8810135">Rabeeh Karimi Mahabadi</a>, <a class="coauthor" href="https://omidmemari.github.io/">Omid Memarrast</a>, Ahmadreza Mosallanezhad, Erfan Noury, Shahab Raji, <b>Mohammad Sadegh Rasooli</b>, <a class="coauthor" href="https://sepidina.github.io/sepideh-sadeghi/">Sepideh Sadeghi</a>, Erfan Sadeqi Azer, <a class="coauthor" href="https://www.linkedin.com/in/nsafisamghabadi">Niloofar Safi Samghabadi</a>, Mahsa Shafaei, <a class="coauthor" href="https://nalab.stanford.edu/team/saber-sheybani/">Saber Sheybani</a>, <a class="coauthor" href="https://iasl.ics.uci.edu/people/ali-tazarv/">Ali Tazarv</a>, and <a class="coauthor" href="https://yyaghoobzadeh.github.io/">Yadollah Yaghoobzadeh</a>.<br>
<em>Transactions of the ACL, 9:1147&ndash;1162, 2021.</em><br>
<span class="pub-links"><small><a href="#pnlu_abstract" onclick="return togglePanel('pnlu_abstract');">[abstract]</a></small> <small><a href="#pnlu_text" onclick="return togglePanel('pnlu_text');">[bibtex]</a></small> <small><a href="https://github.com/persiannlp/parsinlu">[code+data]</a></small></span></p>

<div id="pnlu_text" class="panel" hidden>
<pre class="bibtex">
@article{khashabi-etal-2021-parsinlu,
    title = "{P}arsi{NLU}: A Suite of Language Understanding Challenges for {P}ersian",
    author = "Khashabi, Daniel  and
      Cohan, Arman  and
      Shakeri, Siamak  and
      Hosseini, Pedram  and
      Pezeshkpour, Pouya  and
      Alikhani, Malihe  and
      Aminnaseri, Moin  and
      Bitaab, Marzieh  and
      Brahman, Faeze  and
      Ghazarian, Sarik  and
      Gheini, Mozhdeh  and
      Kabiri, Arman  and
      Mahabadi, Rabeeh Karimi  and
      Memarrast, Omid  and
      Mosallanezhad, Ahmadreza  and
      Noury, Erfan  and
      Raji, Shahab  and
      Rasooli, Mohammad Sadegh  and
      Sadeghi, Sepideh  and
      Azer, Erfan Sadeqi  and
      Samghabadi, Niloofar Safi  and
      Shafaei, Mahsa  and
      Sheybani, Saber  and
      Tazarv, Ali  and
      Yaghoobzadeh, Yadollah",
    journal = "Transactions of the Association for Computational Linguistics",
    volume = "9",
    year = "2021",
    address = "Cambridge, MA",
    publisher = "MIT Press",
    url = "https://aclanthology.org/2021.tacl-1.68",
    doi = "10.1162/tacl_a_00419",
    pages = "1147--1162",
}
</pre>
</div>

<div id="pnlu_abstract" class="panel" hidden>
<p class="abstract">Despite the progress made in recent years in addressing natural language understanding (NLU) challenges, the majority of this progress remains to be concentrated on resource-rich languages like English. This work focuses on Persian language, one of the widely spoken languages in the world, and yet there are few NLU datasets available for this rich language. The availability of high-quality evaluation datasets is a necessity for reliable assessment of the progress on different NLU tasks and domains. We introduce ParsiNLU, the first benchmark in Persian language that includes a range of high-level tasks &ndash; Reading Comprehension, Textual Entailment, etc. These datasets are collected in a multitude of ways, often involving manual annotations by native speakers. This results in over 14.5k new instances across 6 distinct NLU tasks. Besides, we present the first results on state-of-the-art monolingual and multi-lingual pre-trained language-models on this benchmark and compare them with human performance, which provides valuable insights into our ability to tackle natural language understanding challenges in Persian. We hope ParsiNLU fosters further research and advances in Persian language understanding.</p>
</div>
</li>

<li><p><b><a href="https://arxiv.org/abs/2012.05879">Automatic Standardization of Colloquial Persian</a></b><br>
<b>Mohammad Sadegh Rasooli</b>, Farzane Bakhtyari, Fatemeh Shafiei, Mahsa Ravanbakhsh, and <a class="coauthor" href="https://www.cis.upenn.edu/~ccb/">Chris Callison-Burch</a>.<br>
<em>arXiv:2012.05879, Dec. 2020.</em><br>
<span class="pub-links"><small><a href="#shekasteh_abstract" onclick="return togglePanel('shekasteh_abstract');">[abstract]</a></small> <small><a href="#shekasteh_text" onclick="return togglePanel('shekasteh_text');">[bibtex]</a></small> <small><a href="https://github.com/rasoolims/PBreak">[code+data]</a></small></span></p>

<div id="shekasteh_text" class="panel" hidden>
<pre class="bibtex">
@misc{rasooli2020automatic,
      title={Automatic Standardization of Colloquial Persian},
      author={Mohammad Sadegh Rasooli and Farzane Bakhtyari and Fatemeh Shafiei and Mahsa Ravanbakhsh and Chris Callison-Burch},
      year={2020},
      eprint={2012.05879},
      archivePrefix={arXiv},
      primaryClass={cs.CL}
}
</pre>
</div>

<div id="shekasteh_abstract" class="panel" hidden>
<p class="abstract">The Iranian Persian language has two varieties: standard and colloquial. Most natural language processing tools for Persian assume that the text is in standard form: this assumption is wrong in many real applications especially web content. This paper describes a simple and effective standardization approach based on sequence-to-sequence translation. We design an algorithm for generating artificial parallel colloquial-to-standard data for learning a sequence-to-sequence model. Moreover, we annotate a publicly available evaluation data consisting of 1912 sentences from a diverse set of domains. Our intrinsic evaluation shows a higher BLEU score of 62.8 versus 61.7 compared to an off-the-shelf rule-based standardization model in which the original text has a BLEU score of 46.4. We also show that our model improves English-to-Persian machine translation in scenarios for which the training data is from colloquial Persian with 1.4 absolute BLEU score difference in the development data, and 0.8 in the test data.</p>
</div>
</li>

<li><p><b><a href="https://www.aclweb.org/anthology/2020.emnlp-main.663.pdf">Multitask Learning for Cross-Lingual Transfer of Broad-coverage Semantic Dependencies</a></b><br>
<a class="coauthor" href="https://www2.seas.gwu.edu/~aminian/">Maryam Aminian</a>, <b>Mohammad Sadegh Rasooli</b>, and <a class="coauthor" href="https://lti.cmu.edu/people/faculty/diab-mona.html">Mona Diab</a>.<br>
<em>EMNLP 2020.</em><br>
<span class="pub-links"><small><a href="#emnlp20_abstract" onclick="return togglePanel('emnlp20_abstract');">[abstract]</a></small> <small><a href="#emnlp20_text" onclick="return togglePanel('emnlp20_text');">[bibtex]</a></small></span></p>

<div id="emnlp20_text" class="panel" hidden>
<pre class="bibtex">
@inproceedings{aminian-etal-2020-multitask,
    title = "Multitask Learning for Cross-Lingual Transfer of Broad-coverage Semantic Dependencies",
    author = "Aminian, Maryam  and
      Rasooli, Mohammad Sadegh  and
      Diab, Mona",
    booktitle = "Proceedings of the 2020 Conference on Empirical Methods in Natural Language Processing (EMNLP)",
    month = nov,
    year = "2020",
    address = "Online",
    publisher = "Association for Computational Linguistics",
    url = "https://www.aclweb.org/anthology/2020.emnlp-main.663",
    doi = "10.18653/v1/2020.emnlp-main.663",
    pages = "8268--8274",
}
</pre>
</div>

<div id="emnlp20_abstract" class="panel" hidden>
<p class="abstract">We describe a method for developing broad-coverage semantic dependency parsers for languages for which no semantically annotated resource is available. We leverage a multitask learning framework coupled with annotation projection. We use syntactic parsing as the auxiliary task in our multitask setup. Our annotation projection experiments from English to Czech show that our multitask setup yields 3.1% (4.2%) improvement in labeled F1-score on in-domain (out-of-domain) test set compared to a single-task baseline.</p>
</div>
</li>

<li><p><b><a href="https://www.aclweb.org/anthology/N19-1385.pdf">Low-Resource Syntactic Transfer with Unsupervised Source Reordering</a></b><br>
<b>Mohammad Sadegh Rasooli</b> and <a class="coauthor" href="https://research.google/people/michaelcollins/">Michael Collins</a>.<br>
<em>NAACL 2019.</em><br>
<span class="pub-links"><small><a href="#naacl19_abstract" onclick="return togglePanel('naacl19_abstract');">[abstract]</a></small> <small><a href="#naacl19_text" onclick="return togglePanel('naacl19_text');">[bibtex]</a></small></span></p>

<div id="naacl19_text" class="panel" hidden>
<pre class="bibtex">
@inproceedings{rasooli-collins-2019-low,
    title = "Low-Resource Syntactic Transfer with Unsupervised Source Reordering",
    author = "Rasooli, Mohammad Sadegh  and
      Collins, Michael",
    booktitle = "Proceedings of the 2019 Conference of the North {A}merican Chapter of the Association for Computational Linguistics: Human Language Technologies, Volume 1 (Long and Short Papers)",
    month = jun,
    year = "2019",
    address = "Minneapolis, Minnesota",
    publisher = "Association for Computational Linguistics",
    url = "https://www.aclweb.org/anthology/N19-1385",
    doi = "10.18653/v1/N19-1385",
    pages = "3845--3856",
}
</pre>
</div>

<div id="naacl19_abstract" class="panel" hidden>
<p class="abstract">We describe a cross-lingual transfer method for dependency parsing that takes into account the problem of word order differences between source and target languages. Our model only relies on the Bible, a considerably smaller parallel data than the commonly used parallel data in transfer methods. We use the concatenation of projected trees from the Bible corpus, and the gold-standard treebanks in multiple source languages along with cross-lingual word representations. We demonstrate that reordering the source treebanks before training on them for a target language improves the accuracy of languages outside the European language family. Our experiments on 68 treebanks (38 languages) in the Universal Dependencies corpus achieve a high accuracy for all languages. Among them, our experiments on 16 treebanks of 12 non-European languages achieve an average UAS absolute improvement of 3.3% over a state-of-the-art method.</p>
</div>
</li>

<li><p><b><a href="https://www.aclweb.org/anthology/W19-0417.pdf">Cross-Lingual Transfer of Semantic Roles: From Raw Text to Semantic Roles</a></b><br>
<a class="coauthor" href="https://www2.seas.gwu.edu/~aminian/">Maryam Aminian</a>, <b>Mohammad Sadegh Rasooli</b>, and <a class="coauthor" href="https://lti.cmu.edu/people/faculty/diab-mona.html">Mona Diab</a>.<br>
<em>IWCS 2019.</em><br>
<span class="pub-links"><small><a href="#iwcs19_abstract" onclick="return togglePanel('iwcs19_abstract');">[abstract]</a></small> <small><a href="#iwcs19_text" onclick="return togglePanel('iwcs19_text');">[bibtex]</a></small></span></p>

<div id="iwcs19_text" class="panel" hidden>
<pre class="bibtex">
@inproceedings{aminian-etal-2019-cross,
    title = "Cross-Lingual Transfer of Semantic Roles: From Raw Text to Semantic Roles",
    author = "Aminian, Maryam  and
      Rasooli, Mohammad Sadegh  and
      Diab, Mona",
    booktitle = "Proceedings of the 13th International Conference on Computational Semantics - Long Papers",
    month = may,
    year = "2019",
    address = "Gothenburg, Sweden",
    publisher = "Association for Computational Linguistics",
    url = "https://www.aclweb.org/anthology/W19-0417",
    doi = "10.18653/v1/W19-0417",
    pages = "200--210",
}
</pre>
</div>

<div id="iwcs19_abstract" class="panel" hidden>
<p class="abstract">We describe a transfer method based on annotation projection to develop a dependency-based semantic role labeling system for languages for which no supervised linguistic information other than parallel data is available. Unlike previous work that presumes the availability of supervised features such as lemmas, part-of-speech tags, and dependency parse trees, we only make use of word and character features. Our deep model considers using character-based representations as well as unsupervised stem embeddings to alleviate the need for supervised features. Our experiments outperform a state-of-the-art method that uses supervised lexico-syntactic features on 6 out of 7 languages in the Universal Proposition Bank.</p>
</div>
</li>

<li><p><b><a href="/files/thesis.pdf">Cross-Lingual Transfer of Natural Language Processing Systems</a></b><br>
<b>Mohammad Sadegh Rasooli</b>.<br>
<em>PhD Thesis, Columbia University, 2019.</em><br>
<span class="pub-links"><small><a href="#thesis_abstract" onclick="return togglePanel('thesis_abstract');">[abstract]</a></small> <small><a href="#thesis_text" onclick="return togglePanel('thesis_text');">[bibtex]</a></small></span></p>

<div id="thesis_text" class="panel" hidden>
<pre class="bibtex">
@PhdThesis{rasoolithesis,
  author =       {Mohammad Sadegh Rasooli},
  title = {Cross-Lingual Transfer of Natural Language Processing Systems},
  school =       {Columbia University},
  year =         {2018},
  address =      {New York},
  month =        {December},
}
</pre>
</div>

<div id="thesis_abstract" class="panel" hidden>
<p class="abstract">Accurate natural language processing systems rely heavily on annotated datasets. In the absence of such datasets, transfer methods can help to develop a model by transferring annotations from one or more rich-resource languages to the target language of interest. These methods are generally divided into two approaches: 1) annotation projection from translation data, aka parallel data, using supervised models in rich-resource languages, and 2) direct model transfer from annotated datasets in rich-resource languages.<br><br>
In this thesis, we demonstrate different methods for transfer of dependency parsers and sentiment analysis systems. We propose an annotation projection method that performs well in the scenarios for which a large amount of in-domain parallel data is available. We also propose a method which is a combination of annotation projection and direct transfer that can leverage a minimal amount of information from a small out-of-domain parallel dataset to develop highly accurate transfer models. Furthermore, we propose an unsupervised syntactic reordering model to improve the accuracy of dependency parser transfer for non-European languages. Finally, we conduct a diverse set of experiments for the transfer of sentiment analysis systems in different data settings.<br><br>
A summary of our contributions are as follows:<br>
&bull; We develop accurate dependency parsers using parallel text in an annotation projection framework. We make use of the fact that the density of word alignments is a valuable indicator of reliability in annotation projection.<br>
&bull; We develop accurate dependency parsers in the absence of a large amount of parallel data. We use the Bible data, which is in orders of magnitude smaller than a conventional parallel dataset, to provide minimal cues for creating cross-lingual word representations. Our model is also capable of boosting the performance of annotation projection with a large amount of parallel data. Our model develops cross-lingual word representations for going beyond the traditional delexicalized direct transfer methods. Moreover, we propose a simple but effective word translation approach that brings in explicit lexical features from the target language in our direct transfer method.<br>
&bull; We develop different syntactic reordering models that can change the source treebanks in rich-resource languages, thus preventing learning a wrong model for a non-related language. Our experimental results show substantial improvements over non-European languages.<br>
&bull; We develop transfer methods for sentiment analysis in different data availability scenarios. We show that we can leverage cross-lingual word embeddings to create accurate sentiment analysis systems in the absence of annotated data in the target language of interest.<br><br>
We believe that the novelties that we introduce in this thesis indicate the usefulness of transfer methods. This is appealing in practice, especially since we suggest eliminating the requirement for annotating new datasets for low-resource languages which is expensive, if not impossible, to obtain.</p>
</div>
</li>

<li><p><b><a href="https://www.isca-speech.org/archive/Interspeech_2018/pdfs/0062.pdf">Entity-Aware Language Model as an Unsupervised Reranker</a></b><br>
<b>Mohammad Sadegh Rasooli</b> and Sarangarajan Parthasarathy.<br>
<em>INTERSPEECH 2018.</em><br>
<span class="pub-links"><small><a href="#interspeech18_abstract" onclick="return togglePanel('interspeech18_abstract');">[abstract]</a></small> <small><a href="#interspeech18_text" onclick="return togglePanel('interspeech18_text');">[bibtex]</a></small></span></p>

<div id="interspeech18_text" class="panel" hidden>
<pre class="bibtex">
@inproceedings{Rasooli2018,
  author={Mohammad Sadegh Rasooli and Sarangarajan Parthasarathy},
  title={Entity-Aware Language Model as an Unsupervised Reranker},
  year=2018,
  booktitle={Proc. Interspeech 2018},
  pages={406--410},
  doi={10.21437/Interspeech.2018-62},
  url={http://dx.doi.org/10.21437/Interspeech.2018-62}
}
</pre>
</div>

<div id="interspeech18_abstract" class="panel" hidden>
<p class="abstract">In language modeling, it is difficult to incorporate entity relationships from a knowledge-base. One solution is to use a reranker trained with global features, in which global features are derived from n-best lists. However, training such a reranker requires manually annotated n-best lists, which is expensive to obtain. We propose a method based on the contrastive estimation method that alleviates the need for such data. Experiments in the music domain demonstrate that global features, as well as features extracted from an external knowledge-base, can be incorporated into our reranker. Our final model achieves a 0.44 absolute word error rate improvement on the blind test data.</p>
</div>
</li>

<li><p><b><a href="https://link.springer.com/article/10.1007/s10590-017-9202-6">Cross-Lingual Sentiment Transfer with Limited Resources</a></b><br>
<b>Mohammad Sadegh Rasooli</b>, <a class="coauthor" href="http://www.cs.columbia.edu/~noura/">Noura Farra</a>, Axinia Radeva, <a class="coauthor" href="https://taoyds.github.io/">Tao Yu</a>, and <a class="coauthor" href="http://www.cs.columbia.edu/~kathy/">Kathleen McKeown</a>.<br>
<em>Machine Translation, Volume 32, Issue 1&ndash;2, pp. 143&ndash;165, 2018.</em><br>
<span class="pub-links"><small><a href="#mtj17_abstract" onclick="return togglePanel('mtj17_abstract');">[abstract]</a></small> <small><a href="#bib_mtj17_text" onclick="return togglePanel('bib_mtj17_text');">[bibtex]</a></small> <small><a href="https://github.com/rasoolims/senti-lstm">[code]</a></small></span></p>

<div id="bib_mtj17_text" class="panel" hidden>
<pre class="bibtex">
@Article{Rasooli2018,
author="Rasooli, Mohammad Sadegh
and Farra, Noura
and Radeva, Axinia
and Yu, Tao
and McKeown, Kathleen",
title="Cross-lingual sentiment transfer with limited resources",
journal="Machine Translation",
year="2018",
month="Jun",
day="01",
volume="32",
number="1",
pages="143--165",
issn="1573-0573",
doi="10.1007/s10590-017-9202-6",
url="https://doi.org/10.1007/s10590-017-9202-6"
}
</pre>
</div>

<div id="mtj17_abstract" class="panel" hidden>
<p class="abstract">We describe two transfer approaches for building sentiment analysis systems without having gold labeled data in the target language. Unlike previous work that is focused on using only English as the source language and a small number of target languages, we use multiple source languages to learn a more robust sentiment transfer model for 16 languages from different language families. Our approaches explore the potential of using an annotation projection approach and a direct transfer approach using cross-lingual word representations and neural networks. Whereas most previous work relies on machine translation, we show that we can build cross-lingual sentiment analysis systems without machine translation or even high quality parallel data. We have conducted experiments assessing the availability of different resources such as in-domain parallel data, out-of-domain parallel data, and in-domain comparable data. Our experiments show that we can build a robust transfer system whose performance can in some cases approach that of a supervised system.</p>
</div>
</li>

<li><p><b><a href="http://aclweb.org/anthology/I17-2003">Transferring Semantic Roles Using Translation and Syntactic Information</a></b><br>
<a class="coauthor" href="https://www2.seas.gwu.edu/~aminian/">Maryam Aminian</a>, <b>Mohammad Sadegh Rasooli</b>, and <a class="coauthor" href="https://lti.cmu.edu/people/faculty/diab-mona.html">Mona Diab</a>.<br>
<em>IJCNLP 2017.</em><br>
<span class="pub-links"><small><a href="#ijcnlp17_abstract" onclick="return togglePanel('ijcnlp17_abstract');">[abstract]</a></small> <small><a href="#bib_ijcnlp17_text" onclick="return togglePanel('bib_ijcnlp17_text');">[bibtex]</a></small></span></p>

<div id="bib_ijcnlp17_text" class="panel" hidden>
<pre class="bibtex">
@InProceedings{I17-2003,
  author =  "Aminian, Maryam
    and Rasooli, Mohammad Sadegh
    and Diab, Mona",
  title =   "Transferring Semantic Roles Using Translation and Syntactic Information",
  booktitle =   "Proceedings of the Eighth International Joint Conference on Natural Language Processing (Volume 2: Short Papers)",
  year =  "2017",
  publisher =   "Asian Federation of Natural Language Processing",
  pages =   "13--19",
  location =  "Taipei, Taiwan",
  url =   "http://aclweb.org/anthology/I17-2003"
}
</pre>
</div>

<div id="ijcnlp17_abstract" class="panel" hidden>
<p class="abstract">Annotation projection for semantic role labeling is a transfer method that aims to develop systems for resource-poor languages using supervised annotations of a resource-rich language through parallel data. We propose a method that employs information from source and target syntactic dependencies as well as word alignment density to improve the quality of an iterative bootstrapping method. Our experiments yield a 3.5 absolute labeled F-score improvement over a standard annotation projection method.</p>
</div>
</li>

<li><p><b><a href="https://transacl.org/ojs/index.php/tacl/article/view/922/244">Cross-Lingual Syntactic Transfer with Limited Resources</a></b><br>
<b>Mohammad Sadegh Rasooli</b> and <a class="coauthor" href="https://research.google/people/michaelcollins/">Michael Collins</a>.<br>
<em>Transactions of the ACL, 5:279&ndash;293, 2017.</em><br>
<span class="pub-links"><small><a href="#tacl17_abstract" onclick="return togglePanel('tacl17_abstract');">[abstract]</a></small> <small><a href="#bib_tacl17_text" onclick="return togglePanel('bib_tacl17_text');">[bibtex]</a></small> <small><a href="https://github.com/rasoolims/YaraParser/tree/transfer">[code]</a></small></span></p>

<div id="tacl17_abstract" class="panel" hidden>
<p class="abstract">We describe a simple but effective method for cross-lingual syntactic transfer of dependency parsers, in the scenario where a large amount of translation data is not available. The method makes use of three steps: 1) a method for deriving cross-lingual word clusters, which can then be used in a multilingual parser; 2) a method for transferring lexical information from a target language to source language treebanks; 3) a method for integrating these steps with the density-driven annotation projection method of Rasooli and Collins (2015). Experiments show improvements over the state-of-the-art in several languages used in previous work, in a setting where the only source of translation data is the Bible, a considerably smaller corpus than the Europarl corpus used in previous work. Results using the Europarl corpus as a source of translation data show additional improvements over the results of Rasooli and Collins (2015). We conclude with results on 38 datasets from the Universal Dependencies corpora.</p>
</div>

<div id="bib_tacl17_text" class="panel" hidden>
<pre class="bibtex">
@article{rasooli_16,
author = {Rasooli, Mohammad Sadegh and Collins, Michael },
title = {Cross-Lingual Syntactic Transfer with Limited Resources},
journal = {Transactions of the Association for Computational
Linguistics},
volume = {5},
year = {2017},
keywords = {},
issn = {2307-387X},
url = {https://transacl.org/ojs/index.php/tacl/article/view/922},
 pages = {279--293}
}
</pre>
</div>
</li>

<li><p><b><a href="http://www.aclweb.org/anthology/D15-1039">Density-Driven Cross-Lingual Transfer of Dependency Parsers</a></b><br>
<b>Mohammad Sadegh Rasooli</b> and <a class="coauthor" href="https://research.google/people/michaelcollins/">Michael Collins</a>.<br>
<em>EMNLP 2015.</em><br>
<span class="pub-links"><small><a href="#emnlp15_abstract" onclick="return togglePanel('emnlp15_abstract');">[abstract]</a></small> <small><a href="#bib_emnlp15_text" onclick="return togglePanel('bib_emnlp15_text');">[bibtex]</a></small> <small><a href="http://www.cs.columbia.edu/~rasooli/papers/emnlp_presentation_15.pdf">[slides]</a></small> <small><a href="https://vimeo.com/156486643">[video]</a></small> <small><a href="https://github.com/rasoolims/YaraParser/tree/transfer">[code]</a></small></span></p>

<div id="emnlp15_abstract" class="panel" hidden>
<p class="abstract">We present a novel method for the crosslingual transfer of dependency parsers. Our goal is to induce a dependency parser in a target language of interest without any direct supervision: instead we assume access to parallel translations between the target and one or more source languages, and to supervised parsers in the source language(s). Our key contributions are to show the utility of dense projected structures when training the target language parser, and to introduce a novel learning algorithm that makes use of dense structures. Results on several languages show an absolute improvement of 5.51% in average dependency accuracy over the state-of-the-art method of (Ma and Xia, 2014). Our average dependency accuracy of 82.18% compares favourably to the accuracy of fully supervised methods.</p>
</div>

<div id="bib_emnlp15_text" class="panel" hidden>
<pre class="bibtex">
@InProceedings{rasooli-collins:2015:EMNLP,
  author    = {Rasooli, Mohammad Sadegh  and  Collins, Michael},
  title     = {Density-Driven Cross-Lingual Transfer of Dependency Parsers},
  booktitle = {Proceedings of the 2015 Conference on Empirical Methods in Natural Language Processing},
  month     = {September},
  year      = {2015},
  address   = {Lisbon, Portugal},
  publisher = {Association for Computational Linguistics},
  pages     = {328--338},
  url       = {http://aclweb.org/anthology/D15-1039}
}
</pre>
</div>
</li>

<li><p><b><a href="http://www.cs.columbia.edu/~rasooli/papers/On_the_Importance_of_Ezafe_Construction_in_Persian_Parsing.pdf">On the Importance of Ezafe Construction in Persian Parsing</a></b><br>
Alireza Nourian, <b>Mohammad Sadegh Rasooli</b>, Mohsen Imany, and <a class="coauthor" href="https://scholar.google.com/citations?user=m5tCFEoAAAAJ&amp;hl=en">Heshaam Faili</a>.<br>
<em>ACL-IJCNLP 2015.</em><br>
<span class="pub-links"><small><a href="#acl15_abstract" onclick="return togglePanel('acl15_abstract');">[abstract]</a></small> <small><a href="#bib_acl15_text" onclick="return togglePanel('bib_acl15_text');">[bibtex]</a></small> <small><a href="http://www.cs.columbia.edu/~rasooli/papers/acl15_poster.pdf">[poster]</a></small></span></p>

<div id="acl15_abstract" class="panel" hidden>
<p class="abstract">Ezafe construction is an idiosyncratic phenomenon in the Persian language. It is a good indicator for phrase boundaries and dependency relations but mostly does not appear in the text. In this paper, we show that adding information about Ezafe construction can give 4.6% relative improvement in dependency parsing and 9% relative improvement in shallow parsing. For evaluation purposes, Ezafe tags are manually annotated in the Persian dependency treebank. Furthermore, to be able to conduct experiments on shallow parsing, we develop a dependency to shallow phrase structure convertor based on the Persian dependencies.</p>
</div>

<div id="bib_acl15_text" class="panel" hidden>
<pre class="bibtex">
@InProceedings{nourian-EtAl:2015:ACL-IJCNLP,
  author    = {Nourian, Alireza  and  Rasooli, Mohammad Sadegh  and  Imany, Mohsen  and  Faili, Heshaam},
  title     = {On the Importance of Ezafe Construction in Persian Parsing},
  booktitle = {Proceedings of the 53rd Annual Meeting of the Association for Computational Linguistics and the 7th International Joint Conference on Natural Language Processing (Volume 2: Short Papers)},
  month     = {July},
  year      = {2015},
  address   = {Beijing, China},
  publisher = {Association for Computational Linguistics},
  pages     = {877--882},
  url       = {http://www.aclweb.org/anthology/P15-2144}
}
</pre>
</div>
</li>

<li><p><b><a href="http://arxiv.org/pdf/1503.06733v1.pdf">Yara Parser: A Fast and Accurate Dependency Parser</a></b><br>
<b>Mohammad Sadegh Rasooli</b> and <a class="coauthor" href="https://www.cs.rochester.edu/~tetreaul/">Joel Tetreault</a>.<br>
<em>arXiv:1503.06733v2 [cs.CL], 2015.</em><br>
<span class="pub-links"><small><a href="#arxiv15_abstract" onclick="return togglePanel('arxiv15_abstract');">[abstract]</a></small> <small><a href="#bib_arxiv15_text" onclick="return togglePanel('bib_arxiv15_text');">[bibtex]</a></small> <small><a href="https://github.com/yahoo/YaraParser">[code]</a></small></span></p>

<div id="arxiv15_abstract" class="panel" hidden>
<p class="abstract">Dependency parsers are among the most crucial tools in natural language processing as they have many important applications in downstream tasks such as information retrieval, machine translation and knowledge acquisition. We introduce the Yara Parser, a fast and accurate open-source dependency parser based on the arc-eager algorithm and beam search. It achieves an unlabeled accuracy of 93.32 on the standard WSJ test set which ranks it among the top dependency parsers. At its fastest, Yara can parse about 4000 sentences per second when in greedy mode (1 beam). When optimizing for accuracy (using 64 beams and Brown cluster features), Yara can parse 45 sentences per second. The parser can be trained on any syntactic dependency treebank and different options are provided in order to make it more flexible and tunable for specific tasks. It is released with the Apache version 2.0 license and can be used for both commercial and academic purposes. The parser can be found at <a href="https://github.com/yahoo/YaraParser">https://github.com/yahoo/YaraParser</a>.</p>
</div>

<div id="bib_arxiv15_text" class="panel" hidden>
<pre class="bibtex">
@article{DBLP:journals/corr/RasooliT15,
  author    = {Mohammad Sadegh Rasooli and Joel R. Tetreault},
  title     = {Yara Parser: {A} Fast and Accurate Dependency Parser},
  journal   = {CoRR},
  volume    = {abs/1503.06733},
  year      = {2015},
  url       = {http://arxiv.org/abs/1503.06733},
  timestamp = {Thu, 09 Apr 2015 11:33:20 +0200},
  biburl    = {http://dblp.uni-trier.de/rec/bib/journals/corr/RasooliT15},
  bibsource = {dblp computer science bibliography, http://dblp.org}
}
</pre>
</div>
</li>

<li><p><b><a href="http://www.scict.ir/portal/Home/ShowPage.aspx?Object=Publishing&amp;CategoryID=0e14e7d7-7631-4afe-b5d5-314acb3d3e4e&amp;WebPartID=8bf33094-f39f-46f6-98a5-1d5b6220e68d&amp;ID=6c3044fc-2c30-4c44-ab85-a7c8a270ecd0">Persian Syntactic Treebank: a Research Based on Dependency Grammar</a></b><br>
<b>Mohammad Sadegh Rasooli</b>, Manouchehr Kouhestani, and <a class="coauthor" href="https://profile.shirazu.ac.ir/en/~molodi">Amirsaeid Moloodi</a>.<br>
<em>SCICT, 2014; in Persian; ISBN 313-388-3388-81-3.</em></p>
</li>

<li><p><b><a href="http://193.6.4.39/~czap/letoltes/IS14/IS2014/PDF/AUTHOR/IS141114.PDF">Improving Deep Neural Network Acoustic Modeling For Audio Corpus Indexing Under The IARPA Babel Program</a></b><br>
<a class="coauthor" href="https://research.ibm.com/people/xiaodong-cui">Xiaodong Cui</a>, <a class="coauthor" href="https://research.ibm.com/people/brian-kingsbury">Brian Kingsbury</a>, Jia Cui, <a class="coauthor" href="https://scholar.google.com/citations?user=jecEO0EAAAAJ&amp;hl=en">Bhuvana Ramabhadran</a>, <a class="coauthor" href="https://scholar.google.com/citations?user=40bq19cAAAAJ&amp;hl=en">Andrew Rosenberg</a>, <b>Mohammad Sadegh Rasooli</b>, <a class="coauthor" href="https://owenrambow.com/">Owen Rambow</a>, <a class="coauthor" href="https://nyuad.nyu.edu/en/academics/divisions/science/faculty/nizar-habash.html">Nizar Habash</a>, and Vaibhava Goel.<br>
<em>INTERSPEECH 2014.</em><br>
<span class="pub-links"><small><a href="#interspeech14_abstract" onclick="return togglePanel('interspeech14_abstract');">[abstract]</a></small> <small><a href="#bib_interspeech14_text" onclick="return togglePanel('bib_interspeech14_text');">[bibtex]</a></small></span></p>

<div id="interspeech14_abstract" class="panel" hidden>
<p class="abstract">This paper is focused on several techniques that improve deep neural network (DNN) acoustic modeling for audio corpus indexing in the context of the IARPA Babel program. Specifically, fundamental frequency variation (FFV) and channel-aware (CA) features and data augmentation based on stochastic feature mapping (SFM) are investigated not only for improved automatic speech recognition (ASR) performance but also for their impact to the final spoken term detection on the pre-indexed audio corpus. Experimental results on development languages of Babel option period one show that the improved DNN acoustic models can reduce word error rates in ASR and also help the keyword search performance compared to already competitive DNN baseline systems.</p>
</div>

<div id="bib_interspeech14_text" class="panel" hidden>
<pre class="bibtex">
@inproceedings{cui2014improving,
  title={Improving deep neural network acoustic modeling for audio corpus indexing under the IARPA babel program.},
  author={Cui, Xiaodong and Kingsbury, Brian and Cui, Jia and Ramabhadran, Bhuvana and Rosenberg, Andrew and Rasooli, Mohammad Sadegh and Rambow, Owen and Habash, Nizar and Goel, Vaibhava},
  booktitle={INTERSPEECH},
  pages={2103--2107},
  year={2014}
}
</pre>
</div>
</li>

<li><p><b><a href="http://aclweb.org/anthology/P14-1127">Unsupervised Morphology-Based Vocabulary Expansion</a></b><br>
<b>Mohammad Sadegh Rasooli</b>, <a class="coauthor" href="https://www.cs.jhu.edu/faculty/thomas-lippincott/">Thomas Lippincott</a>, <a class="coauthor" href="https://nyuad.nyu.edu/en/academics/divisions/science/faculty/nizar-habash.html">Nizar Habash</a>, and <a class="coauthor" href="https://owenrambow.com/">Owen Rambow</a>.<br>
<em>ACL 2014.</em><br>
<span class="pub-links"><small><a href="#acl14_abstract" onclick="return togglePanel('acl14_abstract');">[abstract]</a></small> <small><a href="#bib_acl14_text" onclick="return togglePanel('bib_acl14_text');">[bibtex]</a></small> <small><a href="http://www.cs.columbia.edu/~rasooli/papers/acl14_poster.pdf">[poster]</a></small></span></p>

<div id="acl14_abstract" class="panel" hidden>
<p class="abstract">We present a novel way of generating unseen words, which is useful for certain applications such as automatic speech recognition or optical character recognition in low-resource languages. We test our vocabulary generator on seven low-resource languages by measuring the decrease in out-of-vocabulary word rate on a held-out test set. The languages we study have very different morphological properties; we show how our results differ depending on the morphological complexity of the language. In our best result (on Assamese), our approach can predict 29% of the token-based out-of-vocabulary with a small amount of unlabeled training data.</p>
</div>

<div id="bib_acl14_text" class="panel" hidden>
<pre class="bibtex">
@InProceedings{rasooli-EtAl:2014:P14-1,
  author    = {Rasooli, Mohammad Sadegh  and  Lippincott, Thomas  and  Habash, Nizar  and  Rambow, Owen},
  title     = {Unsupervised Morphology-Based Vocabulary Expansion},
  booktitle = {Proceedings of the 52nd Annual Meeting of the Association for Computational Linguistics (Volume 1: Long Papers)},
  month     = {June},
  year      = {2014},
  address   = {Baltimore, Maryland},
  publisher = {Association for Computational Linguistics},
  pages     = {1349--1359},
  url       = {http://www.aclweb.org/anthology/P14-1127}
}
</pre>
</div>
</li>

<li><p><b><a href="http://www.cs.columbia.edu/~rasooli/papers/eacl14.pdf">Non-Monotonic Parsing of Fluent Umm I mean Disfluent Sentences</a></b><br>
<b>Mohammad Sadegh Rasooli</b> and <a class="coauthor" href="https://www.cs.rochester.edu/~tetreaul/">Joel Tetreault</a>.<br>
<em>EACL 2014.</em><br>
<span class="pub-links"><small><a href="#eacl14_abstract" onclick="return togglePanel('eacl14_abstract');">[abstract]</a></small> <small><a href="#bib_eacl14_text" onclick="return togglePanel('bib_eacl14_text');">[bibtex]</a></small> <small><a href="http://www.cs.columbia.edu/~rasooli/papers/eacl_slides_14.pptx">[slides]</a></small></span></p>

<div id="eacl14_abstract" class="panel" hidden>
<p class="abstract">Parsing disfluent sentences is a challenging task which involves detecting disfluencies as well as identifying the syntactic structure of the sentence. While there have been several studies recently into solely detecting disfluencies at a high performance level, there has been relatively little work into joint parsing and disfluency detection that has reached that state-of-the-art performance in disfluency detection. We improve upon recent work in this joint task through the use of novel features and learning cascades to produce a model which performs at 82.6 F-score. It outperforms the previous best in disfluency detection on two different evaluations.</p>
</div>

<div id="bib_eacl14_text" class="panel" hidden>
<pre class="bibtex">
@InProceedings{rasooli-tetreault:2014:EACL2014-SP,
  author    = {Rasooli, Mohammad Sadegh  and  Tetreault, Joel},
  title     = {Non-Monotonic Parsing of Fluent Umm I mean Disfluent Sentences},
  booktitle = {Proceedings of the 14th Conference of the European Chapter of the Association for Computational Linguistics, volume 2: Short Papers},
  month     = {April},
  year      = {2014},
  address   = {Gothenburg, Sweden},
  publisher = {Association for Computational Linguistics},
  pages     = {48--53},
  url       = {http://www.aclweb.org/anthology/E14-4010}
}
</pre>
</div>
</li>

<li><p><b><a href="http://www.cs.columbia.edu/~rasooli/papers/parsing_disfluent_sentence.pdf">Joint Parsing and Disfluency Detection in Linear Time</a></b><br>
<b>Mohammad Sadegh Rasooli</b> and <a class="coauthor" href="https://www.cs.rochester.edu/~tetreaul/">Joel Tetreault</a>.<br>
<em>EMNLP 2013.</em><br>
<span class="pub-links"><small><a href="#emnlp13_abstract" onclick="return togglePanel('emnlp13_abstract');">[abstract]</a></small> <small><a href="#bib_emnlp13_text" onclick="return togglePanel('bib_emnlp13_text');">[bibtex]</a></small> <small><a href="http://www.cs.columbia.edu/~rasooli/papers/emnlp_pres.pdf">[slides]</a></small></span></p>

<div id="emnlp13_abstract" class="panel" hidden>
<p class="abstract">We introduce a novel method to jointly parse and detect disfluencies in spoken utterances. Our model can use arbitrary features for parsing sentences and adapt itself with out-of-domain data. We show that our method, based on transition-based parsing, performs at a high level of accuracy for both the parsing and disfluency detection tasks. Additionally, our method is the fastest for the joint task, running in linear time.</p>
</div>

<div id="bib_emnlp13_text" class="panel" hidden>
<pre class="bibtex">
@InProceedings{rasooli-tetreault:2013:EMNLP,
  author    = {Rasooli, Mohammad Sadegh  and  Tetreault, Joel},
  title     = {Joint Parsing and Disfluency Detection in Linear Time},
  booktitle = {Proceedings of the 2013 Conference on Empirical Methods in Natural Language Processing},
  month     = {October},
  year      = {2013},
  address   = {Seattle, Washington, USA},
  publisher = {Association for Computational Linguistics},
  pages     = {124--129},
  url       = {http://www.aclweb.org/anthology/D13-1013}
}
</pre>
</div>
</li>

<li><p><b><a href="http://www.cs.columbia.edu/~rasooli/papers/ijcnlp13.pdf">Orthographic and Morphological Processing for Persian to English Statistical Machine Translation</a></b><br>
<b>Mohammad Sadegh Rasooli</b>, Ahmed El Kholy, and <a class="coauthor" href="https://nyuad.nyu.edu/en/academics/divisions/science/faculty/nizar-habash.html">Nizar Habash</a>.<br>
<em>IJCNLP 2013.</em><br>
<span class="pub-links"><small><a href="#ijcnlp13_abstract" onclick="return togglePanel('ijcnlp13_abstract');">[abstract]</a></small> <small><a href="#bib_ijcnlp13_text" onclick="return togglePanel('bib_ijcnlp13_text');">[bibtex]</a></small> <small><a href="http://www.cs.columbia.edu/~rasooli/papers/ijcnlp13_poster.pdf">[poster]</a></small></span></p>

<div id="ijcnlp13_abstract" class="panel" hidden>
<p class="abstract">In statistical machine translation, data sparsity is a challenging problem especially for languages with rich morphology and inconsistent orthography, such as Persian. We show that orthographic preprocessing and morphological segmentation of Persian verbs in particular improves the translation quality of Persian-English by 1.9 BLEU points on a blind test set.</p>
</div>

<div id="bib_ijcnlp13_text" class="panel" hidden>
<pre class="bibtex">
@InProceedings{rasooli-elkholy-habash:2013:IJCNLP,
  author    = {Rasooli, Mohammad Sadegh  and  El Kholy, Ahmed  and  Habash, Nizar},
  title     = {Orthographic and Morphological Processing for Persian-to-English Statistical Machine Translation},
  booktitle = {Proceedings of the Sixth International Joint Conference on Natural Language Processing},
  month     = {October},
  year      = {2013},
  address   = {Nagoya, Japan},
  publisher = {Asian Federation of Natural Language Processing},
  pages     = {1047--1051},
  url       = {http://www.aclweb.org/anthology/I13-1144}
}
</pre>
</div>
</li>

<li><p><b><a href="http://aclweb.org/anthology/N/N13/N13-1031v2.pdf">Development of a Persian Syntactic Dependency Treebank</a></b><br>
<b>Mohammad Sadegh Rasooli</b>, Manouchehr Kouhestani, and <a class="coauthor" href="https://profile.shirazu.ac.ir/en/~molodi">Amirsaeid Moloodi</a>.<br>
<em>NAACL 2013.</em><br>
<span class="pub-links"><small><a href="#naacl13_abstract" onclick="return togglePanel('naacl13_abstract');">[abstract]</a></small> <small><a href="#bib_naacl13_text" onclick="return togglePanel('bib_naacl13_text');">[bibtex]</a></small> <small><a href="http://www.cs.columbia.edu/~rasooli/papers/naacl13_poster.pdf">[poster]</a></small> <small><a href="/files/Persian_Dependency_Treebank_(PerDT)_V1.1.1%20(1).zip">[data]</a></small></span></p>

<div id="naacl13_abstract" class="panel" hidden>
<p class="abstract">This paper describes the annotation process and linguistic properties of the Persian syntactic dependency treebank. The treebank consists of approximately 30,000 sentences annotated with syntactic roles in addition to morpho-syntactic features. One of the unique features of this treebank is that there are almost 4800 distinct verb lemmas in its sentences making it a valuable resource for educational goals. The treebank is constructed with a bootstrapping approach by means of available tagging and parsing tools and manually correcting the annotations. The data is split into standard train, development and test set in the CoNLL dependency format and is freely available to researchers.</p>
</div>

<div id="bib_naacl13_text" class="panel" hidden>
<pre class="bibtex">
@InProceedings{rasooli-kouhestani-moloodi:2013:NAACL-HLT,
  author    = {Rasooli, Mohammad Sadegh  and  Kouhestani, Manouchehr  and  Moloodi, Amirsaeid},
  title     = {Development of a Persian Syntactic Dependency Treebank},
  booktitle = {Proceedings of the 2013 Conference of the North American Chapter of the Association for Computational Linguistics: Human Language Technologies},
  month     = {June},
  year      = {2013},
  address   = {Atlanta, Georgia},
  publisher = {Association for Computational Linguistics},
  pages     = {306--314},
  url       = {http://www.aclweb.org/anthology/N13-1031}
}
</pre>
</div>
</li>

<li><p><b><a href="http://link.springer.com/chapter/10.1007/978-3-642-38634-3_13">Unsupervised Induction of Persian Semantic Verb Classes Based on Syntactic Information</a></b><br>
<a class="coauthor" href="https://www2.seas.gwu.edu/~aminian/">Maryam Aminian</a>, <b>Mohammad Sadegh Rasooli</b>, and <a class="coauthor" href="https://sharif.edu/~sameti/">Hossein Sameti</a>.<br>
<em>International Conference on Language Processing and Intelligent Information Systems, 2013.</em><br>
<span class="pub-links"><small><a href="#iis13_abstract" onclick="return togglePanel('iis13_abstract');">[abstract]</a></small> <small><a href="#bib_iis13_text" onclick="return togglePanel('bib_iis13_text');">[bibtex]</a></small></span></p>

<div id="iis13_abstract" class="panel" hidden>
<p class="abstract">Automatic induction of semantic verb classes is one of the most challenging tasks in computational lexical semantics with a wide variety of applications in natural language processing. The large number of Persian speakers and the lack of such semantic classes for Persian verbs have motivated us to use unsupervised algorithms for Persian verb clustering. In this paper, we have done experiments on inducing the semantic classes of Persian verbs based on Levin&rsquo;s theory for verb classes. Syntactic information extracted from dependency trees is used as base features for clustering the verbs. Since there has been no manual classification of Persian verbs prior to this paper, we have prepared a manual classification of 265 verbs into 43 semantic classes. We show that spectral clustering algorithm outperforms KMeans and improves on the baseline algorithm with about 17% in F-measure and 0.13 in Rand index.</p>
</div>

<div id="bib_iis13_text" class="panel" hidden>
<pre class="bibtex">
@inproceedings{aminian2013unsupervised,
  title={Unsupervised Induction of Persian Semantic Verb Classes Based on Syntactic Information},
  author={Aminian, Maryam and Rasooli, Mohammad Sadegh and Sameti, Hossein},
  booktitle={Language Processing and Intelligent Information Systems: 20th International Conference, IIS 2013, Warsaw, Poland, June 17-18, 2013, Proceedings},
  volume={7912},
  pages={112},
  year={2013},
  organization={Springer}
}
</pre>
</div>
</li>

<li><p><b><a href="http://jsdp.rcisp.ac.ir/files/site1/user_files_60a4f6/rasoolims-A-10-302-1-bf3a626.pdf">Unsupervised Extraction of Verb Valency in Persian</a></b><br>
<b>Mohammad Sadegh Rasooli</b>, <a class="coauthor" href="https://scholar.google.com/citations?user=M8tgU-wAAAAJ&amp;hl=en">Behrouz Minaei-Bidgoli</a>, <a class="coauthor" href="https://scholar.google.com/citations?user=m5tCFEoAAAAJ&amp;hl=en">Heshaam Faili</a>, and <a class="coauthor" href="https://www2.seas.gwu.edu/~aminian/">Maryam Aminian</a>.<br>
<em>Journal of Signal and Data Processing, 2(18), pp. 3&ndash;12, 2013; in Persian.</em></p>
</li>

<li><p><b><a href="http://www.cs.columbia.edu/~rasooli/papers/W12-0701.pdf">Fast Unsupervised Dependency Parsing with Arc-Standard Transitions</a></b><br>
<b>Mohammad Sadegh Rasooli</b> and <a class="coauthor" href="https://scholar.google.com/citations?user=m5tCFEoAAAAJ&amp;hl=en">Heshaam Faili</a>.<br>
<em>Joint Workshop on Unsupervised and Semi-Supervised Learning in NLP, 2012.</em><br>
<span class="pub-links"><small><a href="#eacl12_abstract" onclick="return togglePanel('eacl12_abstract');">[abstract]</a></small> <small><a href="#bib_eacl12_text" onclick="return togglePanel('bib_eacl12_text');">[bibtex]</a></small></span></p>

<div id="eacl12_abstract" class="panel" hidden>
<p class="abstract">Unsupervised dependency parsing is one of the most challenging tasks in natural languages processing. The task involves finding the best possible dependency trees from raw sentences without getting any aid from annotated data. In this paper, we illustrate that by applying a supervised incremental parsing model to unsupervised parsing; parsing with a linear time complexity will be faster than the other methods. With only 15 training iterations with linear time complexity, we gain results comparable to those of other state of the art methods. By employing two simple universal linguistic rules inspired from the classical dependency grammar, we improve the results in some languages and get the state of the art results. We also test our model on a part of the ongoing Persian dependency treebank. This work is the first work done on the Persian language.</p>
</div>

<div id="bib_eacl12_text" class="panel" hidden>
<pre class="bibtex">
@InProceedings{rasooli-faili:2012:ROBUS-UNSUP2012,
  author    = {Rasooli, Mohammad Sadegh  and  Faili, Heshaam},
  title     = {Fast Unsupervised Dependency Parsing with Arc-Standard Transitions},
  booktitle = {Proceedings of the Joint Workshop on Unsupervised and Semi-Supervised Learning in NLP},
  month     = {April},
  year      = {2012},
  address   = {Avignon, France},
  publisher = {Association for Computational Linguistics},
  pages     = {1--9},
  url       = {http://www.aclweb.org/anthology/W12-0701}
}
</pre>
</div>
</li>

<li><p><b><a href="http://dadegan.ir/sites/default/files/articles/Persian-1390-Persian_Valency_Lexicon.pdf">Persian Verb Valency Lexicon: An Attempt Toward Teaching Persian to Non-native Persian Speakers</a></b><br>
Manouchehr Kouhestani, <a class="coauthor" href="https://profile.shirazu.ac.ir/en/~molodi">Amirsaeid Moloodi</a>, and <b>Mohammad Sadegh Rasooli</b>.<br>
<em>International Conference on Spread of Persian Language and Literature, 2012; in Persian.</em></p>
</li>

<li><p><b><a href="http://www.springerlink.com/content/n3r0181wu2h6p337/">Unsupervised Identification of Persian Compound Verbs</a></b><br>
<b>Mohammad Sadegh Rasooli</b>, <a class="coauthor" href="https://scholar.google.com/citations?user=m5tCFEoAAAAJ&amp;hl=en">Heshaam Faili</a>, and <a class="coauthor" href="https://scholar.google.com/citations?user=M8tgU-wAAAAJ&amp;hl=en">Behrouz Minaei-Bidgoli</a>.<br>
<em>10th Mexican International Conference on Artificial Intelligence (MICAI 2011).</em><br>
<span class="pub-links"><small><a href="#micai11_abstract" onclick="return togglePanel('micai11_abstract');">[abstract]</a></small> <small><a href="#bib_micai11_text" onclick="return togglePanel('bib_micai11_text');">[bibtex]</a></small></span></p>

<div id="micai11_abstract" class="panel" hidden>
<p class="abstract">One of the main tasks related to multiword expressions (MWEs) is compound verb identification. There have been so many works on unsupervised identification of multiword verbs in many languages, but there has not been any conspicuous work on Persian language yet. Persian multiword verbs (known as compound verbs), are a kind of light verb construction (LVC) that have syntactic flexibility such as unrestricted word distance between the light verb and the nonverbal element. Furthermore, the nonverbal element can be inflected. These characteristics have made the task in Persian very difficult. In this paper, two different unsupervised methods have been proposed to automatically detect compound verbs in Persian. In the first method, extending the concept of pointwise mutual information (PMI) measure, a bootstrapping method has been applied. In the second approach, K-means clustering algorithm is used. Our experiments show that the proposed approaches have gained results superior to the baseline which uses PMI measure as its association metric.</p>
</div>

<div id="bib_micai11_text" class="panel" hidden>
<pre class="bibtex">
@inproceedings{Rasooli:2011:UIP:2178197.2178234,
 author = {Rasooli, Mohammad Sadegh and Faili, Heshaam and Minaei-Bidgoli, Behrouz},
 title = {Unsupervised Identification of Persian Compound Verbs},
 booktitle = {Proceedings of the 10th Mexican International Conference on Advances in Artificial Intelligence - Volume Part I},
 series = {MICAI'11},
 year = {2011},
 isbn = {978-3-642-25323-2},
 location = {Puebla, Mexico},
 pages = {394--406},
 numpages = {13},
 url = {http://dx.doi.org/10.1007/978-3-642-25324-9_34},
 doi = {10.1007/978-3-642-25324-9_34},
 acmid = {2178234},
 publisher = {Springer-Verlag},
 address = {Berlin, Heidelberg},
 keywords = {K-means, Persian, bootstrapping, light verb constructions, multiword expression, unsupervised identification},
}
</pre>
</div>
</li>

<li><p><b><a href="http://www.springerlink.com/content/a365384800t25p0g/">Extracting Parallel Paragraphs and Sentences from English-Persian Translated Documents</a></b><br>
<b>Mohammad Sadegh Rasooli</b>, <a class="coauthor" href="https://www.isp.pitt.edu/people/omid-kashefi">Omid Kashefi</a>, and <a class="coauthor" href="https://scholar.google.com/citations?user=M8tgU-wAAAAJ&amp;hl=en">Behrouz Minaei-Bidgoli</a>.<br>
<em>The Seventh Asia Information Retrieval Societies Conference (AIRS 2011).</em><br>
<span class="pub-links"><small><a href="#airs11_abstract" onclick="return togglePanel('airs11_abstract');">[abstract]</a></small> <small><a href="#bib_airs11_text" onclick="return togglePanel('bib_airs11_text');">[bibtex]</a></small></span></p>

<div id="airs11_abstract" class="panel" hidden>
<p class="abstract">The task of sentence and paragraph alignment is essential for preparing parallel texts that are needed in applications such as machine translation. The lack of sufficient linguistic data for under-resourced languages like Persian is a challenging issue. In this paper, we proposed a hybrid sentence and paragraph alignment model on Persian-English parallel documents based on simple linguistic features as well as length similarity between sentences and paragraphs of source and target languages. We apply a small bilingual dictionary of Persian-English nouns, punctuation marks, and length similarity as alignment metrics. We combine these features in a linear model and use genetic algorithm to learn the linear equation weights. Evaluation results show that the extracted features improve the baseline model which is only a length-based one.</p>
</div>

<div id="bib_airs11_text" class="panel" hidden>
<pre class="bibtex">
@inproceedings{Rasooli:2011:EPP:2189339.2189398,
 author = {Rasooli, Mohammad Sadegh and Kashefi, Omid and Minaei-Bidgoli, Behrouz},
 title = {Extracting Parallel Paragraphs and Sentences from English-persian Translated Documents},
 booktitle = {Proceedings of the 7th Asia Conference on Information Retrieval Technology},
 series = {AIRS'11},
 year = {2011},
 isbn = {978-3-642-25630-1},
 location = {Dubai, United Arab Emirates},
 pages = {574--583},
 numpages = {10},
 url = {http://dx.doi.org/10.1007/978-3-642-25631-8_52},
 doi = {10.1007/978-3-642-25631-8_52},
 acmid = {2189398},
 publisher = {Springer-Verlag},
 address = {Berlin, Heidelberg},
 keywords = {English, Persian, bilingual corpus, machine translation, paragraph alignment, parallel corpus, sentence alignment},
}
</pre>
</div>
</li>

<li><p><b><a href="http://www.cs.columbia.edu/~rasooli/papers/VAL-1.pdf">A Syntactic Valency Lexicon for Persian Verbs: The First Steps towards Persian Dependency Treebank</a></b><br>
<b>Mohammad Sadegh Rasooli</b>, <a class="coauthor" href="https://profile.shirazu.ac.ir/en/~molodi">Amirsaeid Moloodi</a>, Manouchehr Kouhestani, and <a class="coauthor" href="https://scholar.google.com/citations?user=M8tgU-wAAAAJ&amp;hl=en">Behrouz Minaei-Bidgoli</a>.<br>
<em>5th Language &amp; Technology Conference (LTC 2011).</em><br>
<span class="pub-links"><small><a href="#bib_ltc11_text" onclick="return togglePanel('bib_ltc11_text');">[bibtex]</a></small> <small><a href="http://dadegan.ir/en/pervallex">[data]</a></small></span></p>

<div id="bib_ltc11_text" class="panel" hidden>
<pre class="bibtex">
@inproceedings{rasooli2011syntactic,
  title={A syntactic valency lexicon for Persian verbs: The first steps towards Persian dependency treebank},
  author={Rasooli, Mohammad Sadegh and Moloodi, Amirsaeid and Kouhestani, Manouchehr and Minaei-Bidgoli, Behrouz},
  booktitle={5th Language \&amp; Technology Conference (LTC): Human Language Technologies as a Challenge for Computer Science and Linguistics},
  pages={227--231},
  year={2011}
}
</pre>
</div>
</li>

<li><p><b><a href="http://ieeexplore.ieee.org/xpl/articleDetails.jsp?tp=&amp;arnumber=6138186&amp;queryText%3Deffect+of+adaptive+spell+checking+in+persian">Effect of Adaptive Spell Checking in Persian</a></b><br>
<b>Mohammad Sadegh Rasooli</b>, <a class="coauthor" href="https://www.isp.pitt.edu/people/omid-kashefi">Omid Kashefi</a>, and <a class="coauthor" href="https://scholar.google.com/citations?user=M8tgU-wAAAAJ&amp;hl=en">Behrouz Minaei-Bidgoli</a>.<br>
<em>7th Conference on Natural Language Processing and Knowledge Engineering (NLPKE 2011).</em><br>
<span class="pub-links"><small><a href="#nlpke11_abstract" onclick="return togglePanel('nlpke11_abstract');">[abstract]</a></small> <small><a href="#bib_nlpke11_text" onclick="return togglePanel('bib_nlpke11_text');">[bibtex]</a></small></span></p>

<div id="nlpke11_abstract" class="panel" hidden>
<p class="abstract">In computers era, the flow of producing digital documents simply overwhelmed the traditional manual spell checking, the worst new type of misspelling called typographical errors have been created by machinery text production and management. Therefore, referring to human intolerable load of digital text's spell checking also the irrecusable ability of computers, including accuracy and speed, automatic spell checking using computer systems would be an important application of computer systems. Different users may have their own misspelling patterns or habits so we believe that using a traditional automatic spell checker using a fix set of rules may not be well performable for all kind of misspelling patterns. Therefore, in this paper, we investigate the effect of adaptive spell checking on Persian language comparing a non-adaptive traditional spell checking. Evaluation results show using adaptive spell checking is superior and more efficient than traditional spell checking with a fix set of rules after a short time of usage.</p>
</div>

<div id="bib_nlpke11_text" class="panel" hidden>
<pre class="bibtex">
@INPROCEEDINGS{6138186,
author={Mohammad Sadegh Rasooli and Omid Kashefi and Behrouz Minaei-Bidgoli},
booktitle={2011 7th International Conference on Natural Language Processing and Knowledge Engineering (NLP-KE)},
title={Effect of adaptive spell checking in Persian},
year={2011},
pages={161-164},
doi={10.1109/NLPKE.2011.6138186},
month={Nov},}
</pre>
</div>
</li>

<li><p><b><a href="http://www.cs.columbia.edu/~rasooli/papers/AnewapproachforPersianspellchecking.pdf">A New Approach for Persian Spellchecking</a></b><br>
<b>Mohammad Sadegh Rasooli</b> and <a class="coauthor" href="https://scholar.google.com/citations?user=M8tgU-wAAAAJ&amp;hl=en">Behrouz Minaei-Bidgoli</a>.<br>
<em>2nd Data Mining Conference (IDMC 2008); in Persian.</em><br>
<span class="pub-links"><small><a href="#idmc08_abstract" onclick="return togglePanel('idmc08_abstract');">[abstract]</a></small> <small><a href="#bib_idmc08_text" onclick="return togglePanel('bib_idmc08_text');">[bibtex]</a></small></span></p>

<div id="idmc08_abstract" class="panel" hidden>
<p class="abstract">In this paper a method for spellchecking is studied through surveying several methods of spellchecking in Persian language. Referring to several methods of spellchecking, challenges and problems facing these methods are reminded. Besides having special attributes, problems of Persian characters in computer editors -for characters which have more than one code in computer- are solved in this method. Therefore, the problem of portability of the program is removed completely. After spellchecking, the program presents the right suggestions to the user. Different approaches for giving suggestions to the users are studied and implemented. In order to find right suggestions of wrong words, the words before and next to the wrong word are used and the wrong word is also analyzed in order to derive three right words from those. Persian nouns, adjectives, adverbs and verbs stemming are studied and implemented in this spellchecker. Persian verb infinitives are divided into categories according to their tense. Stemming is also done based on the tense. Thus, two separated ways for recovering Persian verbs are used. For nouns, the states of being single or plural, definite or indefinite and having affixes are studied. This program can be implemented into Microsoft Office software.</p>
</div>

<div id="bib_idmc08_text" class="panel" hidden>
<pre class="bibtex">
@inproceedings{rasooli2008new,
  title={A new approach for Persian spellchecking},
  author={Mohammad Sadegh Rasooli and Behrouz Minaei-Bidgoli},
  booktitle={2nd Data Mining Conference},
  address = {Tehran, Iran},
  year={2008}
}
</pre>
</div>
</li>

</ul>

<script>
function togglePanel(id) {
  var panel = document.getElementById(id);
  var item = panel.closest('li');
  item.querySelectorAll('.panel').forEach(function (p) { if (p !== panel) p.hidden = true; });
  panel.hidden = !panel.hidden;
  return false;
}
</script>
