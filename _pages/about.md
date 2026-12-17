---
permalink: /
title: null #"About Me"
excerpt: "About me"
author_profile: true
redirect_from:
  - /about/
  - /about.html
hero_slides:
  - image: /assets/images/hero/protein-hero.webp
    link: "#bioemu"
    alt: "Protein conformational ensembles visualized with BioEmu"
    caption: "BioEmu: a biomolecular emulator"
  - image: /assets/images/hero/GP_banner.jpeg
    link: "#expressiveness"
    alt: "On the Expressiveness of Approximate Inference in Bayesian Neural Networks"
    caption: "Uncertainty in Bayesian neural networks"
  - image: /assets/images/hero/survival-banner.png
    link: "#binarization"
    alt: "Kaplan-Meier survival curves illustrating time-to-event analysis"
    caption: "Time-to-event analysis in clinical ML"
  - image: /assets/images/hero/dl-lecture-banner.png
    link: "#intro-to-dl"
    alt: "Mosaic of diagrams from the Introduction to Deep Learning lecture series"
    caption: "Ten lectures on deep learning"
---

<style>
  .page__title {
    display: none;
  }
</style>

{% include hero-carousel.html variant="desktop" %}
<script src="{{ '/assets/js/hero-carousel.js' | relative_url }}" defer></script>

<a id="about" style="display: block; position: relative; top: -500px; visibility: hidden;"></a>
<!-- <h1 style = "margin-top: -1.5rem;">About Me</h1> -->
<h1 class="about-heading">About Me</h1>

<span class="drop-cap">I</span><span class="small-caps">develop machine learning</span> systems
<!-- I develop machine learning systems -->
for cancer care and scientific discovery, connecting modern <span class="small-caps">ai</span> with consequential clinical and biological problems.
<!-- {: .about-p} -->
I am currently an 
<span class="small-caps">ai</span>
scientist,
Assistant Professor of Biomedical Informatics,
and
Assistant Professor of Biochemistry and Molecular Biology
at the 
<span class="sans">Mayo Clinic</span>,
where I lead the
<a href="https://radonc-aida.github.io">
<span class="small-caps">ai</span> and Data Analytics
<span class="small-caps">(aida)</span>
team 
</a>
in the 
Department of Radiation Oncology.
We develop next-generation 
<span class="small-caps">ai</span>
systems to advance cancer diagnosis and treatment.
<!-- See my [faculty page](https://www.mayo.edu/research/faculty/foong-andrew-ph-d/bio-20583559) for research areas. -->
{: .about-p .text-justify .para-run-on}

Prior to joining Mayo Clinic, I was a senior researcher
at
<span class="sans">Microsoft Research</span>
in Cambridge,
<span class="small-caps">uk</span>,
where I developed generative deep learning models for proteins in the 
<span class="small-caps">ai</span> for Science team.
Our work on
<a href="#bioemu" >BioEmu</a>
was featured on the front cover of [*Science*](https://www.science.org/doi/10.1126/science.adv9817).
<!-- {: .about-p} -->
I earned my 
<span class="small-caps">p</span>h.<span class="small-caps">d</span>.
in machine learning,
advised by 
Professor Richard E. Turner,
at the
<span class="sans">University of Cambridge</span>.
My research, combining probabilistic modeling and deep learning, was published at leading machine learning conferences including
<span class="small-caps">n</span>eur<span class="small-caps" style="padding-left: 0.03em;">ips</span>, <span class="small-caps">iclr</span>,
and
<span class="small-caps">icml</span>.
{: .about-p .text-justify .para-indent}

<i>
See my selected [papers](#publications), or visit my Google Scholar [profile](https://scholar.google.com/citations?user=2UOjgIUAAAAJ&hl=en) for a full list.
</i>
{: .about-p}

<span class="small-caps"> contact</span>:<span class="email">
foong.andrew@mayo.edu
</span>


<a id="hiring-news" class="anchor-offset"></a>
<h1 style="margin-top: 3em; margin-bottom: 1.0em;">Hiring News</h1>
<span class="small-caps">i am hiring</span> for <span class="small-caps">ai/ml</span> interns and research fellows in the Mayo Clinic Radiation Oncology <span class="small-caps">ai</span> and Data Analytics team. If you’re interested in doing immediately impactful, technically serious work in healthcare, please apply [here](https://jobs.mayoclinic.org/job/rochester/ai-ml-intern-radiation-oncology/33647/96924204752) for the internship and [here](https://jobs.mayoclinic.org/job/rochester/research-fellow-radiation-oncology/33647/93729609296) for the research fellow position.
All applicants must be based within 100 miles of Mayo Clinic Rochester upon beginning their role.
{: .text-justify}

<a id="experience" class="anchor-offset"></a>
<h1 style="margin-top: 3em; margin-bottom: 1.0em;">Experience</h1>

<div style="display: flex; align-items: flex-start; margin-bottom: 1em;">
  <img src="../assets/mayo_clinic_logo.jpeg" alt="Mayo Clinic logo"
       width="50" height="50" style="width: 50px; height: 50px; margin-right: 15px; flex-shrink: 0; vertical-align: top; margin-top: 9px;" />
  <div style="margin-top: 0;">
    <p style="margin-top: 0;">
      <span class="small-caps" style="display:block; padding-left:1.2em; text-indent:-1.2em;">ai scientist, senior associate consultant</span>
      <span class="small-caps" style="display:block; padding-left:1.2em; text-indent:-1.2em;">assistant professor of biomedical informatics</span>
      <span class="small-caps" style="display:block; padding-left:1.2em; text-indent:-1.2em;">assistant professor of biochemistry <span class="amp">&amp;</span> molecular biology</span>
      <span class="small-caps">mayo clinic</span><br/>
      <span style="font-size: 1.0rem">
      January 2025 – present <br> Rochester, Minnesota, <span class="small-caps">usa</span><br/>
      Department of Radiation Oncology<br/>
      <em><span class="small-caps">ai</span> for cancer treatment</em>
      </span>
    </p>
  </div>
</div>

<div style="display: flex; align-items: flex-start; margin-bottom: 1em;">
  <img src="../assets/msr.jpeg" alt="Microsoft logo"
       width="50" height="50" style="width: 50px; height: 50px; margin-right: 15px; flex-shrink: 0; vertical-align: top; margin-top: 9px;" />
  <div style="margin-top: 0;">
    <p style="margin-top: 0;">
      <span class="small-caps">senior researcher<br> microsoft research</span><br/>
      <span style="font-size: 1.0rem">
      November 2022 – November 2024 <br> Cambridge, <span class="small-caps">uk</span><br/>
      <span class="small-caps">ai</span> for Science team<br/> 
      <em>Generative deep learning for protein structure</em>
      </span>
    </p>
  </div>
</div>

<div style="display: flex; align-items: flex-start; margin-bottom: 1em;">
  <img src="../assets/camlogo.png" alt="University of Cambridge logo"
       width="50" height="50" style="width: 50px; height: 50px; margin-right: 15px; flex-shrink: 0; vertical-align: top; margin-top: 9px;" />
  <div style="margin-top: 0;">
    <p style="margin-top: 0;">
      <span class="small-caps">ph.d. in machine learning<br> university of cambridge</span><br/>
      <span style="font-size: 1.0rem">
      October 2018 – November 2022 <br> Cambridge, <span class="small-caps">uk</span><br/>
      Computational and Biological Learning Laboratory <br/>
      <em>Supervisor</em>: Professor Richard E. Turner<br/>
      <em>Deep learning</em> · <em>Probabilistic modeling</em>
     </span>
    </p>
  </div>
</div>

<div style="display: flex; align-items: flex-start; margin-bottom: 1em;">
  <img src="../assets/deepmind.png" alt="DeepMind logo"
       width="50" height="50" style="width: 50px; height: 50px; margin-right: 15px; flex-shrink: 0; vertical-align: top; margin-top: 9px;" />
  <div style="margin-top: 0;">
    <p style="margin-top: 0;">
      <span class="small-caps">research scientist intern<br> google deepmind</span><br/>
      <span style="font-size: 1.0rem">
      February 2022 – May 2022 <br> London, <span class="small-caps">uk</span><br/>
      <em>Supervisor</em>: Dr. Michalis Titsias<br/>
      <em>Deep generative modeling</em> · <em>Gaussian processes</em>
      </span>
    </p>
  </div>
</div>

<div style="display: flex; align-items: flex-start; margin-bottom: 1em;">
  <img src="../assets/msr.jpeg" alt="Microsoft logo"
       width="50" height="50" style="width: 50px; height: 50px; margin-right: 15px; flex-shrink: 0; vertical-align: top; margin-top: 9px;" />
  <div style="margin-top: 0;">
    <p style="margin-top: 0;">
      <span class="small-caps">research intern<br> microsoft research</span><br/>
      <span style="font-size: 1.0rem">
      July 2021 – October 2021 <br> Cambridge, <span class="small-caps">uk</span><br/>
      <em>Supervisor</em>: Dr. Sebastian Nowozin<br/>
      <em>Deep learning for molecular dynamics simulation</em>
      </span>
    </p>
  </div>
</div>

<div style="display: flex; align-items: flex-start; margin-bottom: 1em;">
  <img src="../assets/camlogo.png" alt="University of Cambridge logo"
       width="50" height="50" style="width: 50px; height: 50px; margin-right: 15px; flex-shrink: 0; vertical-align: top; margin-top: 9px;" />
  <div style="margin-top: 0;">
    <p style="margin-top: 0;">
      <span class="small-caps" style="display:block; padding-left:1.2em; text-indent:-1.2em;">b.a. <span class="amp">&amp;</span> m.eng. in information and computer engineering</span>
      <span class="small-caps">university of cambridge</span><br/>
      <span style="font-size: 1.0rem">
      October 2014 – July 2018 <br> Cambridge, <span class="small-caps">uk</span><br/>
      Department of Engineering<br/>
      <em>First class honours with distinction, top 1–2% in year group</em>
      </span>
    </p>
  </div>
</div>


<p class="fleuron" style="text-align: center; margin-top: 5rem; font-size:1.17em;">❧</p>

<hr class="hr-ghost">

<a id="research-interests" class="anchor-offset"></a>
<h1 style="margin-top: 3em; margin-bottom: 1.0em;">Research Interests</h1>

<i>
More information on my research areas can be found on my Mayo Clinic [faculty page](https://www.mayo.edu/research/faculty/foong-andrew-ph-d/bio-20583559).
</i>

<p style="margin:0;" class="text-justify research-interest-justified">
<span class="sans" style="padding-right: 0.75em;">
<!-- <span style="font-style: italic; font-weight: 400; margin-right: 0.5em;"> -->
  Generative Modeling of Biomolecules
</span>
The release of AlphaFold revolutionized protein structure prediction and design, establishing deep learning techniques such as transformers and diffusion models as the state-of-the-art.
My contributions in this area have focused on going beyond single-structure prediction towards predicting thermodynamic ensembles.
This began with <a href="#timewarp" >Timewarp</a>, which used normalizing flows to predict the future state of molecular dynamics simulations.
I then worked on <a href="#flow-matching">flow matching</a> on the Lie group <span class="small-caps">se(3)</span>, allowing faster sampling of proteins in the “backbone frame” representation introduced by AlphaFold.
More recently, I worked on <a href="#bioemu" >BioEmu</a>, a diffusion model that samples conformational structures which emulate thermodynamic ensembles of proteins.
</p>

<span class="sans" style="padding-right: 0.75em;">
  AI for Healthcare
</span>
In the last few years, <span class="small-caps">ai</span> has moved from a research program in healthcare to an indispensable part of practice. My work in this area covers: (1) using large language models and agentic systems to <a href="#toxicity">mine the electronic health record</a> at scale and <a href="#radoncgpt">summarize information</a> for clinicians; (2) computer vision and generative modeling for medical imaging data such as <span class="small-caps">mr</span>, <span class="small-caps">ct</span> and radiation treatment plans; (3) predicting treatment outcomes using multimodal <span class="small-caps">ai</span> to inform <a href="#binarization">survival analysis</a>; and (4) training and interpreting biological foundation models.
{: .text-justify .research-interest-justified}

<span class="sans" style="padding-right: 0.75em;">
  Bayesian Machine Learning
</span>
In high-stakes applications, it is crucial to provide reliable uncertainty estimates; an <span class="small-caps">ai</span> model should “know what it doesn't know”, so that it can flag responses for human review.
Bayesian inference approaches this by treating uncertainty estimation as an extension of probability theory, providing a consistent mathematical formulation.
When applied to deep learning, Bayesian inference requires intractable integrals that have to be approximated.
I investigated these approximations <a href="#expressiveness">theoretically</a> and <a href="in-between">empirically</a>, revealing issues with simple variational approximations in Bayesian neural networks.
I've also worked on <a href="#pac-bayes"><span class="small-caps">pac</span>-Bayes</a>, a frequentist framework for proving generalization bounds closely related to Bayesian approaches.
{: .text-justify .research-interest-justified}

<span class="sans" style="padding-right: 0.75em;">
  Neural Processes
</span>
Gaussian processes are a well-established Bayesian method for regression with uncertainty.
However, they are limited by the need to hand-specify a kernel function and by poor scaling with dataset size.
<a href="#neural-process-family">Neural processes</a> aim to combine the advantages of Gaussian processes with deep learning by meta-learning a map from datasets to predictive distributions with uncertainty.
My work in this area has focused on incorporating <a href="#convcnp">convolutional structure</a> into neural processes and investigating their theoretical properties.
Neural processes have found high-impact applications in areas from <a href="https://www.nature.com/articles/s41586-025-08897-0">climate modeling</a> to <a href="https://www.nature.com/articles/s41586-024-08328-6">tabular foundation models</a>.
{: .text-justify .research-interest-justified}

<!-- Custom styled HR -->
<hr class="hr-ghost">

<a id="publications" class="anchor-offset"></a>
<h1>Research Papers</h1>

<div style="display:flex; align-items:flex-start; gap:1.2em; margin-bottom:0.5em;">
    <p style="margin:0; font-style: italic;" class="text-justify entry-body">
      For a full list of research papers, see my
      <a href="https://scholar.google.com/citations?user=2UOjgIUAAAAJ&hl=en" target="_blank">
        Google Scholar page</a>. 
      Daggers<span style="font-style: normal;">†</span> denote co-first authorship.
    </p>
</div>


<div style="display:flex; align-items:flex-start; gap:1.2em; margin-bottom:0.5em;">
  <div style="margin-left: calc(50px + 0.8em);">
    <h2 style="margin:0;" class="pub-year">2026</h2>
  </div>
</div>


<!-- Paper -->

<div style="display:flex; align-items:flex-start; gap:0.8em; margin-bottom:2em;">

  <!-- Square thumbnail -->
  <img src="/assets/images/publications/binarization-banner.png"
       alt="toxicity figure"
       width="50" height="50" style="width:50px; height:50px; object-fit:cover; border-radius:6px; flex-shrink:0; margin-top: 6px;">

  <!-- Text content -->
  <div class="entry-body">
    <h3 style="margin:0 0 0.3em 0;">
      <a id="binarization" class="anchor-offset"></a>
      <a href="https://arxiv.org/pdf/2608.04046">
The Cost of Binarizing Survival Outcomes in Clinical Prognostic Modeling
      </a>
    </h3>

    <p style="margin:0 0 0.3em; font-style:italic;">
    Machine Learning for Healthcare <span class="small-caps"><span style="font-style:normal;">(</span>mlhc<span style="font-style:normal; margin:0 0.025em;">)</span></span>
    </p>

    <p style="margin-bottom:0; margin-top:-0.8em; font-size: 1.0rem">
	Shashank Yadav, David M. Routman, <span class="sans">Andrew Y.K. Foong</span>
    </p>

    <p class="text-justify">
When <span class="small-caps">ai</span> is used to predict treatment outcomes, a common practice is to treat it as binary classification – did a patient have the outcome by <span class="small-caps"><span style="font-style: italic;">n</span></span> years, or not?
We show that this simplification isn’t free: in addition to throwing away data (i.e., all patients with fewer than <span class="small-caps"><span style="font-style: italic;">n</span></span> years of follow-up), we also lose fine-grained information about covariate effects.
The good news is there’s a straightforward solution: survival analysis. But in practice this established tool is often ignored in <span class="small-caps">ml</span> papers. We claim this is unnecessarily suboptimal, and that whenever a binary survival model is used, a full survival analysis should be done instead.
    </p>

    <details style="margin-top:0.2em;">
      <summary class="details-summary" style="cursor:pointer; margin-top:-0.8em; font-size:0.82rem; line-height:1.2;">
  <span class="small-caps" style="font-size:1.0rem; line-height:1.2;">abstract</span>
</summary>
      <p style="margin-top:0.4em;" class="text-justify">
Survival analysis is an established framework for analyzing time-to-event data, yet many clinical machine learning studies still binarize the outcome before model training. This practice excludes censored patients, collapses temporal information into a single threshold, and can affect which features are selected as prognostically relevant. We examine the cost of this binarization in the context of Bayesian network (<span class="small-caps">bn</span>) feature selection, using two recent publications as case studies: one that applies <span class="small-caps">bn</span>-based feature selection to a head-and-neck cancer cohort and a second surgical cohort study that, while not <span class="small-caps">bn</span>-based, likewise binarizes its survival endpoint. We replace the binary scoring function with the Cox partial log-likelihood for feature-to-outcome edges, a modification we call the Survival-Aware Bayesian network, and recover prognostic features that binarization misses. Our ablation experiment confirms that the improvement is driven by the time-to-event scoring formulation rather than by retaining more patients. The results generalize across five endpoint-cohort combinations in head-and-neck cancer and extend to three further cancer types (breast, colorectal, and kidney). We propose that clinical studies with survival outcomes should use time-to-event methods by default, as binarization discards the prognostic signal retained by survival analysis.
      </p>
    </details>
  </div>
</div>


<!-- Paper -->

<div style="display:flex; align-items:flex-start; gap:0.8em; margin-bottom:2em;">

  <!-- Square thumbnail -->
  <img src="/assets/images/publications/position-paper-banner.png"
       alt="toxicity figure"
       width="50" height="50" style="width:50px; height:50px; object-fit:cover; border-radius:6px; flex-shrink:0; margin-top: 6px;">

  <!-- Text content -->
  <div class="entry-body">
    <h3 style="margin:0 0 0.3em 0;">
      <a id="bayes-consistent" class="anchor-offset"></a>
      <a href="https://papers.ssrn.com/sol3/papers.cfm?abstract_id=6143772">
      Position: Agentic AI Orchestration Should be Bayes-Consistent
      </a>
    </h3>

    <p style="margin:0 0 0.3em; font-style:italic;">
     International Conference on Machine Learning <span class="small-caps"><span style="font-style:normal;">(</span>icml<span style="font-style:normal; margin:0 0.025em;">)</span></span>
    </p>

    <p style="margin-bottom:0; margin-top:-0.8em; font-size: 1.0rem">
      Theodore Papamarkou, Pierre Alquier, Matthias Bauer, Wray Buntine, Andrew Davison, Gintare Karolina Dziugaite, Maurizio Filippone, <span class="sans">Andrew Y.K. Foong</span>, Vincent Fortuin, Dimitris Fouskakis, Eyke Hüllermeier, Theofanis Karaletsos, Mohammad Emtiyaz Khan, Nikita Kotelevskii, Salem Lahlou, Yingzhen Li, Fang Liu, Clare Lyle, Thomas Möllenhoff, Konstantina Palla, Maxim Panov, Yusuf Sale, Kajetan Schweighofer, Artem Shelmanov, Siddharth Swaroop, Martin Trapp, Willem Waegeman, Andrew Gordon Wilson, Alexey Zaytsev
    </p>

    <p class="text-justify">
    Modern <span class="small-caps">llm</span>-powered systems are increasingly asked not just to reason, but to make decisions under uncertainty – choosing tools, allocating resources, and coordinating with humans. This paper argues that while individual <span class="small-caps">llm</span>s need not be fully Bayesian, the control layer orchestrating agentic <span class="small-caps">ai</span> should follow Bayesian decision principles to maintain calibrated beliefs and make coherent, utility-aware choices.
    </p>

    <details style="margin-top:0.2em;">
      <summary class="details-summary" style="cursor:pointer; margin-top:-0.8em; font-size:0.82rem; line-height:1.2;">
  <span class="small-caps" style="font-size:1.0rem; line-height:1.2;">abstract</span>
</summary>
      <p style="margin-top:0.4em;" class="text-justify">
      <span class="small-caps">llm</span>s excel at predictive tasks and complex reasoning tasks, but many high-value deployments rely on decisions under uncertainty, for example, which tool to call, which expert to consult, or how many resources to invest. While the usefulness and feasibility of Bayesian approaches remain unclear for <span class="small-caps">llm</span> inference, this position paper argues that the control layer of an agentic <span class="small-caps">ai</span> system (that orchestrates <span class="small-caps">llm</span>s and tools) is a clear case where Bayesian principles should shine. Bayesian decision theory provides a framework for agentic systems that can help to maintain beliefs over task-relevant latent quantities, to update these beliefs from observed agentic and human-<span class="small-caps">ai</span> interactions, and to choose actions. Making <span class="small-caps">llm</span>s themselves explicitly Bayesian belief-updating engines remains computationally intensive and conceptually nontrivial as a general modeling target. In contrast, this paper argues that coherent decision-making requires Bayesian principles at the level of the agentic system, not necessarily the <span class="small-caps">llm</span> agent parameters. This paper articulates practical properties for Bayesian control that fit modern agentic <span class="small-caps">ai</span> systems and human-<span class="small-caps">ai</span> collaboration, and provides concrete examples and design patterns to illustrate how calibrated beliefs and utility-aware policies can improve agentic <span class="small-caps">ai</span> orchestration.
      </p>
    </details>
  </div>
</div>


<!-- Paper -->
<div style="display:flex; align-items:flex-start; gap:0.8em; margin-bottom:2em;">

  <!-- Square thumbnail -->
  <img src="/assets/images/publications/ehr-sae-banner.png"
       alt="EHR SAE figure"
       width="50" height="50" style="width:50px; height:50px; object-fit:cover; border-radius:6px; flex-shrink:0; margin-top: 6px;">

  <!-- Text content -->
  <div class="entry-body">
    <h3 style="margin:0 0 0.3em 0;">
      <a id="ehr-sae" class="anchor-offset"></a>
      <a href="https://openreview.net/forum?id=evQ2B5kjmh">
        Probing Clinical Concepts in an EHR Foundation Model via Sparse Autoencoders
      </a>
    </h3>

    <p style="margin:0 0 0.3em; font-style:italic;">
      <span class="small-caps">icml</span> Workshop on Mechanistic Interpretability
    </p>

    <p style="margin-bottom:0; margin-top:-0.8em; font-size: 1.0rem">
      Shashank Yadav, David M. Routman, <span class="sans">Andrew Y.K. Foong</span>
    </p>

    <p class="text-justify">
      This paper extends sparse autoencoder-based mechanistic interpretability to electronic health record foundation models, revealing that a transformer trained on <span class="small-caps">mimic-iv</span> learns a clinical ontology distinct from the <span class="small-caps">icd</span> system, with candidate clinical syndromes encoded as single monosemantic features. The learned features are validated by alignment with held-out <span class="small-caps">icd</span> phenotypes and by activation patching experiments that produce measurable downstream effects.
    </p>

    <details style="margin-top:0.2em;">
      <summary class="details-summary" style="cursor:pointer; margin-top:-0.8em; font-size:0.82rem; line-height:1.2;">
  <span class="small-caps" style="font-size:1.0rem; line-height:1.2;">abstract</span>
</summary>
      <p style="margin-top:0.4em;" class="text-justify">
        Foundation models (<span class="small-caps">fm</span>s) trained on large electronic health record (<span class="small-caps">ehr</span>) datasets can predict patient outcomes, but it is difficult to know what medical knowledge they have acquired. Unlike chatbot <span class="small-caps">llm</span>s, <span class="small-caps">ehr</span>-<span class="small-caps">fm</span>s are being considered for high-stakes clinical deployment, making it especially important to audit what they have learned beyond predictive accuracy. We apply sparse autoencoders (<span class="small-caps">sae</span>s) to a transformer-based <span class="small-caps">fm</span> trained on the <span class="small-caps">mimic-iv</span> dataset, extending <span class="small-caps">sae</span>-based mechanistic interpretability to <span class="small-caps">fm</span>s trained on clinical event streams. We use <span class="small-caps">llm</span>-based interpretation to characterize learned features, revealing that <span class="small-caps">ehr</span> models learn a clinical ontology distinct from the International Classification of Diseases (<span class="small-caps">icd</span>) system. We show that learned features are organized by prevalence and that the model encodes candidate matches to known clinical syndromes as single monosemantic features. Syndromic features are composed from lower-level features through cross-layer information-flow circuits that we probe via activation patching. We validate the learned features along two axes: external validity, where feature activations align with held-out <span class="small-caps">icd</span> phenotypes, and interventional consistency, where activation patching produces measurable downstream effects in source-target pairs. Together, these results demonstrate the utility of <span class="small-caps">sae</span>s as an interpretive layer for <span class="small-caps">ehr</span> foundation models.
      </p>
    </details>
  </div>
</div>


<div style="display:flex; align-items:flex-start; gap:1.2em; margin-bottom:0.5em;">
  <div style="margin-left: calc(50px + 0.8em);">
    <h2 style="margin:0;" class="pub-year">2025</h2>
  </div>
</div>


<!-- Paper -->
<div style="display:flex; align-items:flex-start; gap:0.8em; margin-bottom:2em;">

  <!-- Square thumbnail -->
  <img src="/assets/images/publications/toxicity-extraction-banner.png"
       alt="toxicity figure"
       width="50" height="50" style="width:50px; height:50px; object-fit:cover; border-radius:6px; flex-shrink:0; margin-top: 6px;">

  <!-- Text content -->
  <div class="entry-body">
    <h3 style="margin:0 0 0.3em 0;">
      <a id="toxicity" class="anchor-offset"></a>
      <a href="https://www.sciencedirect.com/science/article/pii/S0167814025053526">
      Large Language Models for Toxicity Extraction in Oncology Trials: A Real-World Benchmark in Prostate Radiotherapy
      </a>
    </h3>

    <p style="margin:0 0 0.3em; font-style:italic;">
      Radiotherapy and Oncology
    </p>

    <p style="margin-bottom:0; margin-top:-0.8em; font-size: 1.0rem">
      Federico Mastroleo, Mariana Borras-Osorio, Shiv Patel, Sarah Peterson, Renthony Wilson, Mi Zhou, Satomi Shiraishi, <span class="sans">Andrew Y.K. Foong</span>, David Routman, Mark R. Waddle
    </p>

    <p class="text-justify">
    This study evaluates the accuracy and cost-effectiveness of off-the-shelf large language models for extracting <span class="small-caps">ctcae</span>-graded toxicities from a prospective prostate radiotherapy trial. The results show that modern <span class="small-caps">llm</span>s achieve near-human inter-rater reliability at low cost, supporting their feasibility for scalable toxicity monitoring in clinical research despite remaining limitations in grade-level accuracy.
    </p>

    <details style="margin-top:0.2em;">
      <summary class="details-summary" style="cursor:pointer; margin-top:-0.8em; font-size:0.82rem; line-height:1.2;">
  <span class="small-caps" style="font-size:1.0rem; line-height:1.2;">abstract</span>
</summary>
      <p style="margin-top:0.4em;">
        <span style="font-style: italic;">Background</span>:
        Accurate toxicity assessment is critical in oncology trials, yet current reporting frameworks such as the Common Terminology Criteria for Adverse Events (<span class="small-caps">ctcae</span>) remain labor-intensive and subject to inter-observer variability. Large language models (<span class="small-caps">llm</span>s) offer potential to automate extraction and grading of adverse events from clinical notes and patient-reported outcomes (<span class="small-caps">pro</span>s), but their comparative performance and cost-effectiveness remain underexplored.
        <span style="display:block; margin-top:0.5em;"></span>
        <span style="font-style: italic;">Methods</span>:
        We evaluated five off-the-shelf <span class="small-caps">llms</span> (Gemini 2.0 Flash, Gemini 2.5 Flash, Gemini 2.5 Pro, <span class="small-caps">gpt</span>-4o, and <span class="small-caps">gpt</span>-5) using a rule-augmented few-shot prompting strategy to extract <span class="small-caps">ctcae</span>-graded gastrointestinal and genitourinary toxicities from a prospective prostate radiotherapy trial (<span class="small-caps">nct</span>02874014; n = 55 patients, 8,968 toxicity records). Binary and grade-level accuracy, precision, recall, specificity, <span class="small-caps">f1</span> score, Cohen’s kappa, and computational costs were assessed.
        <span style="display:block; margin-top:0.5em;"></span>
        <span style="font-style: italic;">Results</span>:
        All models achieved high binary accuracy (84.6–87.4 %) and moderate grade accuracy (79.1–82.3 %). <span class="small-caps">gpt</span>-4o reached the best binary (87.4 %) and grade (83.5 %) accuracy, while Gemini 2.5 Pro demonstrated highest sensitivity (74.0 %). Specificity peaked with <span class="small-caps">gpt</span>-4o (96.0 %). Cohen’s kappa values indicated moderate agreement (0.552–0.560 for binary; 0.401–0.465 for grades). Costs for the entire extraction varied substantially: Gemini 2.0 Flash delivered competitive accuracy at $0.77 total, whereas Gemini 2.5 Pro and <span class="small-caps">gpt</span>-5 exceeded $21.
        <span style="display:block; margin-top:0.5em;"></span>
        <span style="font-style: italic;">Conclusions</span>:
        Off-the-shelf <span class="small-caps">llm</span>s can extract clinically relevant toxicities with performance approaching human inter-rater reliability, at variable but often negligible costs. While grade-level accuracy remains limited, <span class="small-caps">llm</span> integration into oncology workflows is feasible, offering scalable, low-cost support for toxicity monitoring and data abstraction in clinical research.
      </p>
    </details>
  </div>
</div>



<!-- Paper -->
<div style="display:flex; align-items:flex-start; gap:0.8em; margin-bottom:2em;">

  <!-- Square thumbnail -->
  <img src="/assets/images/publications/toxicity-review-banner.png"
       alt="toxicity figure"
       width="50" height="50" style="width:50px; height:50px; object-fit:cover; border-radius:6px; flex-shrink:0; margin-top: 6px;">

  <!-- Text content -->
  <div class="entry-body">
    <h3 style="margin:0 0 0.3em 0;">
      <a href="https://www.sciencedirect.com/science/article/pii/S2405632425000733">
        From BERT to GPT-4: A Systematic Review of AI-Driven Toxicity Extraction and Grading in Radiation Oncology
      </a>
    </h3>

    <p style="margin:0 0 0.3em; font-style:italic;">
      Technical Innovations <span class="amp">&amp;</span> Patient Support in Radiation Oncology
    </p>

    <p style="margin-bottom:0; margin-top:-0.8em; font-size: 1.0rem">
      Federico Mastroleo, Mariana Borras-Osorio, Shiv Patel, Sarah Peterson, Renthony Wilson, Mohammad Javad Namazi, Mi Zhou, Satomi Shiraishi, <span class="sans">Andrew Y.K. Foong</span>, David Routman, Mark R. Waddle
    </p>

    <p class="text-justify">
    This systematic review examines how natural language processing and large language models are being used to extract and synthesize toxicity data from radiation oncology records. Across five studies, current approaches demonstrate promise but remain limited by single-center data, generalizability challenges, and computational and privacy constraints, highlighting the need for scalable, secure multi-center solutions.
    </p>

    <details style="margin-top:0.2em;">
      <summary class="details-summary" style="cursor:pointer; margin-top:-0.8em; font-size:0.82rem; line-height:1.2;">
  <span class="small-caps" style="font-size:1.0rem; line-height:1.2;">abstract</span>
</summary>
      <p style="margin-top:0.4em;">
        <span style="font-style: italic;">Background</span>: Toxicity assessment is a fundamental component of radiation therapy patient management. Natural language processing (<span class="small-caps">nlp</span>) and large language models (<span class="small-caps">llm</span>s) are transforming clinical practice by efficiently extracting and synthesizing information from electronic health records (<span class="small-caps">ehr</span>s). This systematic review evaluates the current literature on the use of <span class="small-caps">nlp</span> and <span class="small-caps">llm</span>s to extract toxicity data from radiation oncology records.
        <span style="display:block; margin-top:0.5em;"></span>
        <span style="font-style: italic;">Methods</span>: Three databases were systematically searched on 14 March 2025 for English-language studies. Two reviewers screened the articles and extracted available data. Discrepancies were resolved by a third reviewer. The review adhered to <span class="small-caps">prisma</span> guidelines.
        <span style="display:block; margin-top:0.5em;"></span>
        <span style="font-style: italic;">Results</span>: We identified 246 manuscripts; after screening, five studies were included. Four studies focused on identifying toxicity terms and linking them to <span class="small-caps">ctcae</span> terms, while severity grading or longitudinal tracking of toxicities was addressed by two studies. One study explored the summarization capabilities of <span class="small-caps">llm</span> to convert free text or patient surveys into concise clinician notes/chatbot responses. Included studies utilized transformer models (<span class="small-caps">bert</span>, Bio<span class="small-caps">bert</span>, Clinical Longformer) for recognition and grading tasks; rule-based systems (Apache <span class="small-caps">ctakes</span>, <span class="small-caps">ideal-x</span>) used dictionaries and negation detection rules for toxicity identification. <span class="small-caps">gpt</span>-4 demonstrated zero-shot summarization and response capabilities for patient-reported outcomes. All included studies were single-center. Common challenges identified were limited generalizability, difficulty recognizing rare or negated toxicities, privacy concerns, and substantial computing requirements for fine-tuning transformer-based models.
        <span style="display:block; margin-top:0.5em;"></span>
        <span style="font-style: italic;">Conclusions</span>: Current research primarily focused on three basic tasks and three categories of models. Multi-center datasets and secure, lightweight deployment methods are needed before widespread integration into routine radiation oncology practice can be considered.
      </p>
    </details>
  </div>
</div>



<!-- Paper -->
<div style="display:flex; align-items:flex-start; gap:0.8em; margin-bottom:2em;">

  <!-- Square thumbnail -->
  <img src="/assets/images/publications/radoncgpt-banner.png"
       alt="RadOncGPT figure"
       width="50" height="50" style="width:50px; height:50px; object-fit:cover; border-radius:6px; flex-shrink:0; margin-top: 6px;">

  <!-- Text content -->
  <div class="entry-body">
    <h3 style="margin:0 0 0.3em 0;">
      <a id="radoncgpt" class="anchor-offset"></a>
      <a href="https://arxiv.org/abs/2509.25540">
        RadOnc-GPT: An Autonomous LLM Agent for Real-Time Patient Outcomes Labeling at Scale
      </a>
    </h3>

    <p style="margin:0 0 0.3em; font-style:italic;">
      arXiv preprint
    </p>

    <p style="margin-bottom:0; margin-top:-0.8em; font-size: 1.0rem">
      Jason Holmes, Yuexing Hao, Mariana Borras-Osorio, Federico Mastroleo, Santiago Romero Brufau, Valentina Carducci, Katie M. Van Abel, David M. Routman, <span class="sans">Andrew Y.K. Foong</span>, Liv M. Muller, Satomi Shiraishi, Daniel K. Ebner, Daniel J. Ma, Sameer R. Keole, Samir H. Patel, Mirek Fatyga, Martin Bues, Brad J. Stish, Yolanda I. Garces, Michelle A. Neben Wittich, Robert L. Foote, Sujay A. Vora, Nadia N. Laack, Mark R. Waddle, Wei Liu
    </p>

    <p class="text-justify">
    RadOnc-<span class="small-caps">gpt</span> is an autonomous large language model agent designed to replace manual labeling by retrieving patient-specific data, synthesizing structured and unstructured clinical evidence, and producing real-time, structured outcomes at scale in radiation oncology. We validate the system across a tiered framework, demonstrating reliable structured data retrieval and accurate labeling of complex clinical outcomes, including osteoradionecrosis and cancer recurrence across independent cohorts.
    </p>

    <details style="margin-top:0.2em;">
      <summary class="details-summary" style="cursor:pointer; margin-top:-0.8em; font-size:0.82rem; line-height:1.2;">
  <span class="small-caps" style="font-size:1.0rem; line-height:1.2;">abstract</span>
</summary>
      <p style="margin-top:0.4em;" class="text-justify">
        Manual labeling limits the scale, accuracy, and timeliness of patient outcomes research in radiation oncology. We present RadOnc-<span class="small-caps">gpt</span>, an autonomous large language model <span class="small-caps">(llm)</span>-based agent capable of independently retrieving patient-specific information, iteratively assessing evidence, and returning structured outcomes. Our evaluation explicitly validates RadOnc-<span class="small-caps">gpt</span> across two clearly defined tiers of increasing complexity: (1) a structured quality assurance <span class="small-caps">(qa)</span> tier, assessing the accurate retrieval of demographic and radiotherapy treatment plan details, followed by (2) a complex clinical outcomes labeling tier involving determination of mandibular osteoradionecrosis <span class="small-caps">(orn)</span> in head-and-neck cancer patients and detection of cancer recurrence in independent prostate and head-and-neck cancer cohorts requiring combined interpretation of structured and unstructured patient data. The <span class="small-caps">qa</span> tier establishes foundational trust in structured-data retrieval, a critical prerequisite for successful complex clinical outcome labeling.
      </p>
    </details>
  </div>
</div>



<div style="display:flex; align-items:flex-start; gap:0.8em; margin-bottom:2em;">

  <!-- Square thumbnail -->
  <img src="/assets/images/publications/bioemu-banner.png"
       alt="BioEmu figure"
       width="50" height="50" style="width:50px; height:50px; object-fit:cover; border-radius:6px; flex-shrink:0; margin-top: 6px;">

  <!-- Text content -->
  <div class="entry-body">
    <!-- Remove default top margin so it lines up with the image -->
    <h3 style="margin:0 0 0.0em 0;">
      <a id="bioemu" class="anchor-offset"></a>
      <a href="https://www.science.org/doi/10.1126/science.adv9817">
        Scalable Emulation of Protein Equilibrium Ensembles With Generative Deep Learning
      </a>
    </h3>

    <p style="margin:0 0 0.0em; font-style:italic;">
      Science
    </p>

    <p style="margin-bottom:0; margin-top:-0.8em; font-size:1.0rem">
      Sarah Lewis†, Tim Hempel†, José Jiménez-Luna†, Michael Gastegger†, Yu Xie†, <span class="sans">Andrew Y.K. Foong</span>†, Victor García Satorras†, Osama Abdin†, Bastiaan S. Veeling†, Iryna Zaporozhets, Yaoyi Chen, Soojung Yang, Arne Schneuing, Jigyasa Nigam, Federico Barbero, Vincent Stimper, Andrew Campbell, Jason Yim, Marten Lienen, Yu Shi, Shuxin Zheng, Hannes Schulz, Usman Munir, Cecilia Clementi, Frank Noé
    </p>

    <p class="text-justify">
    BioEmu is a generative deep-learning model that rapidly predicts the diverse shapes proteins adopt in nature, dramatically speeding up analyses that typically require lengthy molecular simulations. By efficiently uncovering functionally important protein movements, BioEmu accelerates drug discovery and provides a powerful computational tool to explore biological mechanisms previously inaccessible due to technical limitations.
    </p>

    <details style="margin-top:0.2em;">
      <summary class="details-summary" style="cursor:pointer; margin-top:-0.8em; font-size:0.82rem; line-height:1.2;">
  <span class="small-caps" style="font-size:1.0rem; line-height:1.2;">abstract</span>
</summary>
      <p style="margin-top:0.4em;" class="text-justify">
       Following the sequence and structure revolutions, predicting the dynamical mechanisms of proteins that implement biological function remains an outstanding scientific challenge. Several experimental techniques and molecular dynamics <span class="small-caps">(md)</span> simulations can, in principle, determine conformational states, binding configurations and their probabilities, but suffer from low throughput. Here we develop a Biomolecular Emulator (BioEmu), a generative deep learning system that can generate thousands of statistically independent samples from the protein structure ensemble per hour on a single graphical processing unit. By leveraging novel training methods and vast data of protein structures, over 200 milliseconds of <span class="small-caps">md</span> simulation, and experimental protein stabilities, BioEmu’s protein ensembles represent equilibrium in a range of challenging and practically relevant metrics. Qualitatively, BioEmu samples many functionally relevant conformational changes, ranging from formation of cryptic pockets, over unfolding of specific protein regions, to large-scale domain rearrangements. Quantitatively, BioEmu samples protein conformations with relative free energy errors around 1 kcal/mol, as validated against millisecond-timescale <span class="small-caps">md</span> simulation and experimentally-measured protein stabilities. By simultaneously emulating structural ensembles and thermodynamic properties, BioEmu reveals mechanistic insights, such as the causes for fold destabilization of mutants, and can efficiently provide experimentally-testable hypotheses.
      </p>
    </details>
  </div>
</div>


<div style="display:flex; align-items:flex-start; gap:1.2em; margin-bottom:0.5em;">
  <div style="margin-left: calc(50px + 0.8em);">
    <h2 style="margin:0;" class="pub-year">2024</h2>
  </div>
</div>


<div style="display:flex; align-items:flex-start; gap:0.8em; margin-bottom:2em;">

  <!-- Square thumbnail -->
  <img src="/assets/images/publications/motif-banner.png"
       alt="Motif figure"
       width="50" height="50" style="width:50px; height:50px; object-fit:cover; border-radius:6px; flex-shrink:0; margin-top: 6px;">

  <!-- Text content -->
  <div class="entry-body">
    <h3 style="margin:0 0 0.3em 0; font-variant-numeric: lining-nums;">
      <a href="https://pmc.ncbi.nlm.nih.gov/articles/PMC10802670/pdf/nihpp-2401.04082v2.pdf">
        Improved Motif-Scaffolding with SE(3) Flow Matching
      </a>
    </h3>

    <p style="margin:0 0 0.3em; font-style:italic;">
      Transactions on Machine Learning Research <span class="small-caps"><span style="font-style:normal;">(</span>tmlr<span style="font-style:normal; margin:0 0.025em;">)</span></span>
    </p>

    <p style="margin-bottom:0; margin-top:-0.8em; font-size: 1.0rem">
      Jason Yim, Andrew Campbell, Emile Mathieu, <span class="sans">Andrew Y.K. Foong</span>, Michael Gastegger, José Jiménez-Luna, Sarah Lewis, Victor Garcia Satorras, Bastiaan S. Veeling, Frank Noé, Regina Barzilay, Tommi S. Jaakkola
    </p>

    <p class="text-justify">
    Designing proteins around functional motifs is now possible with generative models, but often at the cost of structural diversity. We introduce motif-aware extensions to FrameFlow that expand the space of viable motif-scaffolds, yielding more diverse and designable proteins across a broad benchmark of biological motifs.
    </p>

    <details style="margin-top:0.2em;">
      <summary class="details-summary" style="cursor:pointer; margin-top:-0.8em; font-size:0.82rem; line-height:1.2;">
  <span class="small-caps" style="font-size:1.0rem; line-height:1.2;">abstract</span>
</summary>
      <p style="margin-top:0.4em;" class="text-justify">
        Protein design often begins with the knowledge of a desired function from a motif which motif-scaffolding aims to construct a functional protein around. Recently, generative models have achieved breakthrough success in designing scaffolds for a range of motifs. However, generated scaffolds tend to lack structural diversity, which can hinder success in wet-lab validation. In this work, we extend FrameFlow, an <span class="small-caps">se(3)</span> flow matching model for protein backbone generation, to perform motif-scaffolding with two complementary approaches. The first is motif amortization, in which FrameFlow is trained with the motif as input using a data augmentation strategy. The second is motif guidance, which performs scaffolding using an estimate of the conditional score from FrameFlow without additional training. On a benchmark of 24 biologically meaningful motifs, we show our method achieves 2.5 times more designable and unique motif-scaffolds compared to state-of-the-art. Code: <a href="https://github.com/microsoft/protein-frame-flow"><span class="email" style="font-size: 0.9em;">https://github.com/microsoft/protein-frame-flow</span></a>
      </p>
    </details>
  </div>
</div>



<div style="display:flex; align-items:flex-start; gap:1.2em; margin-bottom:0.5em;">
  <div style="margin-left: calc(50px + 0.8em);">
    <h2 style="margin:0;" class="pub-year">2023</h2>
  </div>
</div>

<div style="display:flex; align-items:flex-start; gap:0.8em; margin-bottom:2em;">

  <!-- Square thumbnail -->
  <img src="/assets/images/publications/frameflow-banner.png"
       alt="FrameFlow figure"
       width="50" height="50" style="width:50px; height:50px; object-fit:cover; border-radius:6px; flex-shrink:0; margin-top: 6px;">

  <!-- Text content -->
  <div class="entry-body">
    <h3 style="margin:0 0 0.3em 0; font-variant-numeric: lining-nums;">
      <a id="flow-matching" class="anchor-offset"></a>
      <a href="https://www.mlsb.io/papers_2023/Fast_protein_backbone_generation_with_SE3_flow_matching.pdf">
        Fast Protein Backbone Generation with SE(3) Flow Matching
      </a>
    </h3>

    <p style="margin:0 0 0.3em; font-style:italic;">
      <span class="small-caps">n</span>eur<span class="small-caps" style="padding-left: 0.03em;">ips</span> Machine Learning for Structural Biology workshop <span class="small-caps"><span style="font-style:normal;">(</span>mlsb<span style="font-style:normal; margin:0 0.025em;">)</span></span>
    </p>

    <p style="margin-bottom:0; margin-top:-0.8em; font-size: 1.0rem">
      Jason Yim, Andrew Campbell, <span class="sans">Andrew Y.K. Foong</span>, Michael Gastegger,
      José Jiménez-Luna, Sarah Lewis, Victor Garcia Satorras, Bastiaan S. Veeling,
      Regina Barzilay, Tommi Jaakkola, Frank Noé
    </p>

    <p class="text-justify">
    FrameFlow is a generative model that rapidly produces realistic protein backbones by using flow matching on the <span class="small-caps">se(3)</span> geometry group, significantly improving computational efficiency over previous diffusion-based approaches. By generating higher-quality proteins at a fraction of the computational cost, FrameFlow streamlines the design of novel proteins, making drug development and biological research more efficient.
    </p>

    <details style="margin-top:0.2em;">
      <summary class="details-summary" style="cursor:pointer; margin-top:-0.8em; font-size:0.82rem; line-height:1.2;">
  <span class="small-caps" style="font-size:1.0rem; line-height:1.2;">abstract</span>
</summary>
      <p style="margin-top:0.4em;" class="text-justify">
        We present FrameFlow, a method for fast protein backbone generation using <span class="small-caps">se(3)</span> flow matching. Specifically, we adapt FrameDiff, a state-of-the-art diffusion model, to the flow-matching generative modeling paradigm. We show how flow matching can be applied on <span class="small-caps">se(3)</span> and propose modifications during training to effectively learn the vector field. Compared to FrameDiff, FrameFlow requires five times fewer sampling timesteps while achieving two fold better designability. The ability to generate high quality protein samples at a fraction of the cost of previous methods paves the way towards more efficient generative models in de novo protein design.
      </p>
    </details>
  </div>
</div>


<!-- Paper -->
<div style="display:flex; align-items:flex-start; gap:0.8em; margin-bottom:2em;">

  <!-- Square thumbnail -->
  <img src="/assets/images/publications/acnp-banner.png"
       alt="Autoregressive Conditional Neural Processes figure"
       width="50" height="50" style="width:50px; height:50px; object-fit:cover; border-radius:6px; flex-shrink:0; margin-top: 6px;">

  <!-- Text content -->
  <div class="entry-body">
    <h3 style="margin:0 0 0.3em 0;">
      <a href="https://openreview.net/forum?id=OAsXFPBfTBh">
        Autoregressive Conditional Neural Processes
      </a>
    </h3>

    <p style="margin:0 0 0.3em; font-style:italic;">
      International Conference on Learning Representations <span class="small-caps"><span style="font-style:normal;">(</span>iclr<span style="font-style:normal; margin:0 0.025em;">)</span></span>
    </p>

    <p style="margin-bottom:0; margin-top:-0.8em; font-size: 1.0rem">
      Wessel Bruinsma†, Stratis Markou†, James Requeima†, <span class="sans">Andrew Y.K. Foong</span>†,
      Anna Vaughan, Tom Andersson, Anthony Buonomo, Scott Hosking, Richard E. Turner
    </p>

    <p class="text-justify">
    Autoregressive Conditional Neural Processes enhance the flexibility of Conditional Neural Processes (popular meta-learning models) by making predictions sequentially rather than independently, without complicating training or requiring approximate inference. This simple yet powerful approach enables accurate modeling of complex dependencies in data, achieving results competitive with sophisticated models at substantially reduced computational cost, which is particularly valuable in tasks like clinical time-series prediction.
    </p>

    <details style="margin-top:0.2em;">
      <summary class="details-summary" style="cursor:pointer; margin-top:-0.8em; font-size:0.82rem; line-height:1.2;">
  <span class="small-caps" style="font-size:1.0rem; line-height:1.2;">abstract</span>
</summary>
      <p style="margin-top:0.4em;" class="text-justify">
        Conditional neural processes (<span class="small-caps">cnp</span>s; Garnelo et al., 2018a) are attractive meta-learning models which produce well-calibrated predictions and are trainable via a simple maximum likelihood procedure. Although <span class="small-caps">cnp</span>s have many advantages, they are unable to model dependencies in their predictions. Various works propose solutions to this, but these come at the cost of either requiring approximate inference or being limited to Gaussian predictions. In this work, we instead propose to change how <span class="small-caps">cnp</span>s are deployed at test time, without any modifications to the model or training procedure. Instead of making predictions independently for every target point, we autoregressively define a joint predictive distribution using the chain rule of probability, taking inspiration from the neural autoregressive density estimator <span class="small-caps">(nade)</span> literature. We show that this simple procedure allows factorised Gaussian <span class="small-caps">cnp</span>s to model highly dependent, non-Gaussian predictive distributions. Perhaps surprisingly, in an extensive range of tasks with synthetic and real data, we show that <span class="small-caps">cnp</span>s in autoregressive <span class="small-caps">(ar)</span> mode not only significantly outperform non-<span class="small-caps">ar</span> <span class="small-caps">cnp</span>s, but are also competitive with more sophisticated models that are significantly more computationally expensive and challenging to train.
      </p>
    </details>
  </div>
</div>


<!-- Paper -->
<div style="display:flex; align-items:flex-start; gap:0.8em; margin-bottom:2em;">

  <!-- Square thumbnail -->
  <img src="/assets/images/publications/timewarp-banner.png"
       alt="Timewarp figure"
       width="50" height="50" style="width:50px; height:50px; object-fit:cover; border-radius:6px; flex-shrink:0; margin-top: 6px;">

  <!-- Text content -->
  <div class="entry-body">
    <h3 style="margin:0 0 0.3em 0;">
      <a id="timewarp" class="anchor-offset"></a>
      <a href="https://arxiv.org/abs/2302.01170">
        Timewarp: Transferable Acceleration of Molecular Dynamics by Learning Time-Coarsened Dynamics
      </a>
    </h3>

    <p style="margin:0 0 0.3em; font-style:italic;">
      Neural Information Processing Systems <span class="small-caps" style="font-style:normal;">(</span><span class="small-caps">n</span>eur<span class="small-caps" style="padding-left: 0.03em;">ips</span><span class="small-caps" style="font-style:normal; padding-left: 0.03em;">)</span> spotlight presentation
    </p>

    <p style="margin-bottom:0; margin-top:-0.8em; font-size: 1.0rem">
      Leon Klein†, <span class="sans">Andrew Y.K. Foong</span>†, Tor Erlend Fjelde†, Bruno Mlodozeniec†,
      Marc Brockschmidt, Sebastian Nowozin, Frank Noé, Ryota Tomioka
    </p>

    <p class="text-justify">
    Timewarp accelerates molecular dynamics simulations by using machine learning to predict longer-time dynamics directly, enabling researchers to efficiently explore protein behavior occurring over biologically relevant timescales. Uniquely, its learned dynamics are transferable across different molecular systems, significantly reducing computational time and enabling rapid investigation of protein folding and binding processes relevant to drug discovery.
    </p>

    <details style="margin-top:0.2em;">
      <summary class="details-summary" style="cursor:pointer; margin-top:-0.8em; font-size:0.82rem; line-height:1.2;">
  <span class="small-caps" style="font-size:1.0rem; line-height:1.2;">abstract</span>
</summary>
      <p style="margin-top:0.4em;" class="text-justify">
        Molecular dynamics <span class="small-caps">(md)</span> simulation is a widely used technique to simulate molecular systems, most commonly at the all-atom resolution where the equations of motion are integrated with timesteps on the order of femtoseconds (1&nbsp;fs = 10<sup>−15</sup>&nbsp;s). <span class="small-caps">md</span> is often used to compute equilibrium properties, which requires sampling from an equilibrium distribution such as the Boltzmann distribution. However, many important processes, such as binding and folding, occur over timescales of milliseconds or beyond, and cannot be efficiently sampled with conventional <span class="small-caps">md</span>. Furthermore, new <span class="small-caps">md</span> simulations need to be performed from scratch for each molecular system studied. We present Timewarp, an enhanced sampling method which uses a normalising flow as a proposal distribution in a Markov chain Monte Carlo method targeting the Boltzmann distribution. The flow is trained offline on <span class="small-caps">md</span> trajectories and learns to make large steps in time, simulating the molecular dynamics of 10<sup>5</sup>−10<sup>6</sup>&nbsp;fs. Crucially, Timewarp is transferable between molecular systems: once trained, we show that it generalises to unseen small peptides (2–4 amino acids), exploring their metastable states and providing wall-clock acceleration when sampling compared to standard <span class="small-caps">md</span>. Our method constitutes an important step towards developing general, transferable algorithms for accelerating <span class="small-caps">md</span>.
      </p>
    </details>
  </div>
</div>

<div style="display:flex; align-items:flex-start; gap:1.2em; margin-bottom:0.5em;">
  <div style="margin-left: calc(50px + 0.8em);">
    <h2 style="margin:0;" class="pub-year">2022</h2>
  </div>
</div>


<!-- Paper -->
<div style="display:flex; align-items:flex-start; gap:0.8em; margin-bottom:2em;">

  <!-- Square thumbnail -->
  <img src="/assets/images/publications/thesis-banner.png"
       alt="Thesis figure"
       width="50" height="50" style="width:50px; height:50px; object-fit:cover; border-radius:6px; flex-shrink:0; margin-top: 6px;">

  <!-- Text content -->
  <div class="entry-body">
    <h3 style="margin:0 0 0.3em 0;">
      <a href="https://www.repository.cam.ac.uk/items/bb696578-0b93-44da-82e9-4896a1ab9266">
        Approximate Inference in Bayesian Neural Networks and Translation Equivariant Neural Processes
      </a>
    </h3>

    <p style="margin:0 0 0.3em; font-style:italic;">
      <span class="small-caps">p</span>h.<span class="small-caps">d</span>. thesis, University of Cambridge 
    </p>

    <p style="margin-bottom:0; margin-top:-0.8em; font-size: 1.0rem">
      <span class="sans">Andrew Y.K. Foong</span>
    </p>

    <p class="text-justify">
    This thesis investigates two probabilistic frameworks for modelling uncertainty in machine learning, Bayesian neural networks and neural processes, and highlights both theoretical limits and architectural advances. It shows where popular inference methods fall short in capturing uncertainty, and introduces Convolutional Neural Processes, which leverage spatial symmetries to improve predictions when structure in the data allows.
    </p>

    <details style="margin-top:0.2em;">
      <summary class="details-summary" style="cursor:pointer; margin-top:-0.8em; font-size:0.82rem; line-height:1.2;">
  <span class="small-caps" style="font-size:1.0rem; line-height:1.2;">abstract</span>
</summary>
      <p style="margin-top:0.4em;" class="text-justify">
       It has been a longstanding goal in machine learning to develop flexible prediction methods that ‘know what they don’t know’ – when faced with an out-of-distribution input, these models should signal their uncertainty rather than be confidently wrong. This thesis is concerned with two such probabilistic machine learning models: Bayesian neural networks and neural processes. Bayesian neural networks are a classical model that has been the subject of research since the 1990s. They rely on Bayesian inference to represent uncertainty in the weights of a neural network. On the other hand, neural processes are a recently introduced model that relies on meta-learning rather than Bayesian inference to obtain uncertainty estimates.

       This thesis provides contributions to both of these research areas. For Bayesian neural networks, we provide a theoretical and empirical study of the quality of common variational methods in approximating the Bayesian predictive distribution. We show that for single-hidden layer networks with <span class="small-caps">r</span>e<span class="small-caps">lu</span> activation functions, there are fundamental limitations concerning the representation of in-between uncertainty: increased uncertainty in between well separated regions of low uncertainty. We show that this theoretical limitation doesn’t apply for deeper networks. However, in practice, in-between uncertainty is a feature of the exact predictive distribution that is still often lost by approximate inference, even with deep networks.

       In the second part of this thesis, we focus on neural processes. In contrast to Bayesian neural networks, neural processes do not rely on approximate inference. Instead, they use neural networks to directly parameterise the map from a dataset to the posterior predictive stochastic process conditioned on that dataset. In this thesis we introduce the convolutional neural process, a new kind of neural process architecture which incorporates translation equivariance into its predictions. We show that when this symmetry is an appropriate assumption, convolutional neural processes outperform their standard multilayer perceptron-based and attentive counterparts on a variety of regression benchmarks. 
      </p>
    </details>
  </div>
</div>

<div style="display:flex; align-items:flex-start; gap:1.2em; margin-bottom:0.5em;">
  <div style="margin-left: calc(50px + 0.8em);">
    <h2 style="margin:0;" class="pub-year">2021</h2>
  </div>
</div>


<!-- Paper -->
<div style="display:flex; align-items:flex-start; gap:0.8em; margin-bottom:2em;">

  <!-- Square thumbnail -->
  <img src="/assets/images/publications/bnn-collapsed-banner.png"
       alt="Collapsed Variational Bounds for bnns figure"
       width="50" height="50" style="width:50px; height:50px; object-fit:cover; border-radius:6px; flex-shrink:0; margin-top: 6px;">

  <!-- Text content -->
  <div class="entry-body">
    <h3 style="margin:0 0 0.3em 0;">
      <a href="https://openreview.net/forum?id=ykN3tbJ0qmX">
        Collapsed Variational Bounds for Bayesian Neural Networks
      </a>
    </h3>

    <p style="margin:0 0 0.3em; font-style:italic;">
      Neural Information Processing Systems <span class="small-caps" style="font-style:normal;">(</span><span class="small-caps">n</span>eur<span class="small-caps" style="padding-left: 0.03em;">ips</span><span class="small-caps" style="font-style:normal; padding-left: 0.03em;">)</span>
    </p>

    <p style="margin-bottom:0; margin-top:-0.8em; font-size: 1.0rem">
      Marcin B. Tomczak, Siddharth Swaroop, <span class="sans">Andrew Y.K. Foong</span>, Richard E. Turner
    </p>

    <p class="text-justify">
    This paper introduces tighter variational bounds for Bayesian neural networks by treating prior parameters as latent variables and collapsing the bound analytically. The result is improved performance of mean-field variational inference in deep models along with a more principled way to learn hierarchical priors.
    </p>

    <details style="margin-top:0.2em;">
      <summary class="details-summary" style="cursor:pointer; margin-top:-0.8em; font-size:0.82rem; line-height:1.2;">
  <span class="small-caps" style="font-size:1.0rem; line-height:1.2;">abstract</span>
</summary>
      <p style="margin-top:0.4em;" class="text-justify">
        Recent interest in learning large variational Bayesian Neural Networks <span class="small-caps">(bnn</span>s<span class="small-caps">)</span>  has been partly hampered by poor predictive performance caused by underfitting, and their performance is known to be very sensitive to the prior over weights. Current practice often fixes the prior parameters to standard values or tunes them using heuristics or cross-validation. In this paper, we treat prior parameters in a distributional way by extending the model and collapsing the variational bound with respect to their posteriors. This leads to novel and tighter Evidence Lower Bounds <span class="small-caps">(elbo</span>s<span class="small-caps">)</span> for performing variational inference <span class="small-caps">(vi)</span> in <span class="small-caps">(bnn</span>s<span class="small-caps">)</span>. Our experiments show that the new bounds significantly improve the performance of Gaussian mean-field <span class="small-caps">vi</span> applied to <span class="small-caps">(bnn</span>s<span class="small-caps">)</span> on a variety of data sets, demonstrating that mean-field <span class="small-caps">vi</span> works well even in deep models. We also find that the tighter <span class="small-caps">(elbo</span>s<span class="small-caps">)</span> can be good optimization targets for learning the hyperparameters of hierarchical priors.
      </p>
    </details>
  </div>
</div>

<!-- Paper -->
<div style="display:flex; align-items:flex-start; gap:0.8em; margin-bottom:2em;">

  <!-- Square thumbnail -->
  <img src="/assets/images/publications/pacbayes-smalldata-banner.png"
       alt="pac-Bayes Small Data figure"
       width="50" height="50" style="width:50px; height:50px; object-fit:cover; border-radius:6px; flex-shrink:0; margin-top: 6px;">

  <!-- Text content -->
  <div class="entry-body">
    <h3 style="margin:0 0 0.3em 0;">
      <a id="pac-bayes" class="anchor-offset"></a>
      <a href="https://arxiv.org/abs/2106.03542">
        How Tight Can PAC-Bayes be in the Small Data Regime?
      </a>
    </h3>

    <p style="margin:0 0 0.3em; font-style:italic;">
      Neural Information Processing Systems <span class="small-caps" style="font-style:normal;">(</span><span class="small-caps">n</span>eur<span class="small-caps" style="padding-left: 0.03em;">ips</span><span class="small-caps" style="font-style:normal; padding-left: 0.03em;">)</span>
    </p>    

    <p style="margin-bottom:0; margin-top:-0.8em; font-size: 1.0rem">
      <span class="sans">Andrew Y.K. Foong</span>†, Wessel P. Bruinsma†, David R. Burt, and Richard E. Turner
    </p>

    <p class="text-justify">
    This paper investigates how tight <span class="small-caps">pac</span>-Bayes bounds (tools used to estimate generalization error) can be when applied to small datasets, where each data point matters greatly. It reveals unexpected theoretical limits on <span class="small-caps">pac</span>-Bayes performance, demonstrating that while <span class="small-caps">pac</span>-Bayes bounds outperform standard test-set methods by using all available data, they still fall short of optimal test-set bounds in highly controlled scenarios.
    </p>

    <details style="margin-top:0.2em;">
      <summary class="details-summary" style="cursor:pointer; margin-top:-0.8em; font-size:0.82rem; line-height:1.2;">
  <span class="small-caps" style="font-size:1.0rem; line-height:1.2;">abstract</span>
</summary>
      <p style="margin-top:0.4em;" class="text-justify">
        In this paper, we investigate the question: Given a small number of datapoints, for example <span class="small-caps"><span style="font-style: italic;">n</span></span> = 30, how tight can <span class="small-caps">pac</span>-Bayes and test set bounds be made? For such small datasets, test set bounds adversely affect generalisation performance by discarding data. In this setting, <span class="small-caps">pac</span>-Bayes bounds are especially attractive, due to their ability to use all the data to simultaneously learn a posterior and bound its generalisation risk. We focus on the case of i.i.d. data with a bounded loss and consider the generic <span class="small-caps">pac</span>-Bayes theorem of Germain et al. (2009) and Begin et al. (2016). While their theorem is known to recover many existing <span class="small-caps">pac</span>-Bayes bounds, it is unclear what the tightest bound derivable from their framework is. Surprisingly, we show that for a fixed learning algorithm and dataset, the tightest bound of this form coincides with the tightest bound of the more restrictive family of bounds considered in Catoni (2007). In contrast, in the more natural case of distributions over datasets, we give examples (both analytic and numerical) showing that the family of bounds in Catoni (2007) can be suboptimal. Within the proof framework of Germain et al. (2009) and Begin et al. (2016), we establish a lower bound on the best bound achievable in expectation, which recovers the Chernoff test set bound in the case when the posterior is equal to the prior. Finally, to illustrate how tight these bounds can potentially be, we study a synthetic one-dimensional classification task in which it is feasible to meta-learn both the prior and the form of the bound to obtain the tightest <span class="small-caps">pac</span>-Bayes and test set bounds possible. We find that in this simple, controlled scenario, <span class="small-caps">pac</span>-Bayes bounds are surprisingly competitive with comparable, commonly used Chernoff test set bounds. However, the sharpest test set bounds still lead to better guarantees on the generalisation error than the <span class="small-caps">pac</span>-Bayes bounds we consider.
      </p>
    </details>
  </div>
</div>


<!-- Paper -->
<div style="display:flex; align-items:flex-start; gap:0.8em; margin-bottom:2em;">

  <!-- Square thumbnail -->
  <img src="/assets/images/publications/gnp-banner.png"
       alt="Gaussian Neural Process figure"
       width="50" height="50" style="width:50px; height:50px; object-fit:cover; border-radius:6px; flex-shrink:0; margin-top: 6px;">

  <!-- Text content -->
  <div class="entry-body">
    <h3 style="margin:0 0 0.3em 0;">
      <a href="https://arxiv.org/abs/2101.03606">
        The Gaussian Neural Process
      </a>
    </h3>

    <p style="margin:0 0 0.3em; font-style:italic;">
      Advances in Approximate Bayesian Inference <span class="small-caps"><span style="font-style:normal;">(</span>aabi<span style="font-style:normal; padding-left: 0.05em;">)</span></span>
    </p>    

    <p style="margin-bottom:0; margin-top:-0.8em; font-size: 1.0rem">
      Wessel P. Bruinsma, James Requeima, <span class="sans">Andrew Y.K. Foong</span>,
      Jonathan Gordon, and Richard E. Turner
    </p>

    <p class="text-justify">
    This paper introduces the Gaussian Neural Process, a new model that captures correlations in predictions and incorporates translation symmetry. By addressing key limitations of existing Neural Processes, the Gaussian Neural Process improves predictive accuracy, broadening their applicability in meta-learning and tasks requiring robust uncertainty estimation.
    </p>

    <details style="margin-top:0.2em;">
      <summary class="details-summary" style="cursor:pointer; margin-top:-0.8em; font-size:0.82rem; line-height:1.2;">
  <span class="small-caps" style="font-size:1.0rem; line-height:1.2;">abstract</span>
</summary>
      <p style="margin-top:0.4em;" class="text-justify">
        Neural Processes (<span class="small-caps">np</span>s; Garnelo et al., 2018a,b) are a rich class of models for meta-learning that map data sets directly to predictive stochastic processes. We provide a rigorous analysis of the standard maximum-likelihood objective used to train conditional <span class="small-caps">np</span>s. Moreover, we propose a new member to the Neural Process family called the Gaussian Neural Process <span class="small-caps">(gnp)</span>, which models predictive correlations, incorporates translation equivariance, provides universal approximation guarantees, and demonstrates encouraging performance.
      </p>
    </details>
  </div>
</div>



<div style="display:flex; align-items:flex-start; gap:1.2em; margin-bottom:0.5em;">
  <div style="margin-left: calc(50px + 0.8em);">
    <h2 style="margin:0;" class="pub-year">2020</h2>
  </div>
</div>


<div style="display:flex; align-items:flex-start; gap:0.8em; margin-bottom:2em;">

  <!-- Square thumbnail -->
  <img src="/assets/images/publications/convnp-banner.png"
       alt="ConvNP figure"
       width="50" height="50" style="width:50px; height:50px; object-fit:cover; border-radius:6px; flex-shrink:0; margin-top: 6px;">

  <!-- Text content -->
  <div class="entry-body">
    <h3 style="margin:0 0 0.3em 0;">
      <a href="https://arxiv.org/abs/2007.01332">
        Meta-Learning Stationary Stochastic Process Prediction with Convolutional Neural Processes
      </a>
    </h3>

    <p style="margin:0 0 0.3em; font-style:italic;">
      Neural Information Processing Systems <span class="small-caps" style="font-style:normal;">(</span><span class="small-caps">n</span>eur<span class="small-caps" style="padding-left: 0.03em;">ips</span><span class="small-caps" style="font-style:normal; padding-left: 0.03em;">)</span>
    </p>

    <p style="margin-bottom:0; margin-top:-0.8em; font-size: 1.0rem">
      <span class="sans">Andrew Y.K. Foong</span>†, Wessel P. Bruinsma†, Jonathan Gordon†, Yann Dubois,
      James Requeima, and Richard E. Turner
    </p>

    <p class="text-justify">
    This follow-up paper builds on Conv<span class="small-caps">cnp</span>s by enabling predictions that capture dependencies in structured data, improving coherence in tasks like image completion and spatio-temporal forecasting. Conv<span class="small-caps">np</span>s also introduce a simpler and more effective training approach for latent variable models compared with previous latent neural process models.
    </p>

    <details style="margin-top:0.2em;">
      <summary class="details-summary" style="cursor:pointer; margin-top:-0.8em; font-size:0.82rem; line-height:1.2;">
  <span class="small-caps" style="font-size:1.0rem; line-height:1.2;">abstract</span>
</summary>
      <p style="margin-top:0.4em;" class="text-justify">
        Stationary stochastic processes <span class="small-caps">(sp</span>s<span class="small-caps">)</span> are a key component of many probabilistic models, such as those for off-the-grid spatio-temporal data. They enable the statistical symmetry of underlying physical phenomena to be leveraged, thereby aiding generalization. Prediction in such models can be viewed as a translation equivariant map from observed data sets to predictive <span class="small-caps">sp</span>s, emphasizing the intimate relationship between stationarity and equivariance. Building on this, we propose the Convolutional Neural Process (Conv<span class="small-caps">np</span>), which endows Neural Processes <span class="small-caps">(np</span>s<span class="small-caps">)</span> with translation equivariance and extends convolutional conditional <span class="small-caps">np</span>s to allow for dependencies in the predictive distribution. The latter enables Conv<span class="small-caps">np</span>s to be deployed in settings which require coherent samples, such as Thompson sampling or conditional image completion. Moreover, we propose a new maximum-likelihood objective to replace the standard <span class="small-caps">elbo</span> objective in <span class="small-caps">np</span>s, which conceptually simplifies the framework and empirically improves performance. We demonstrate the strong performance and generalization capabilities of Conv<span class="small-caps">np</span>s on 1<span class="small-caps">d</span> regression, image completion, and various tasks with real-world spatio-temporal data.
      </p>
    </details>
  </div>
</div>


<!-- Paper -->
<div style="display:flex; align-items:flex-start; gap:0.8em; margin-bottom:2em;">

  <!-- Square thumbnail -->
  <img src="/assets/images/publications/convcnp-banner.png"
       alt="Convolutional Conditional Neural Processes figure"
       width="50" height="50" style="width:50px; height:50px; object-fit:cover; border-radius:6px; flex-shrink:0; margin-top: 6px;">

  <!-- Text content -->
  <div class="entry-body">
    <h3 style="margin:0 0 0.3em 0;">
      <a id="convcnp" class="anchor-offset"></a>
      <a href="https://arxiv.org/abs/1910.13556">
        Convolutional Conditional Neural Processes
      </a>
    </h3>

    <p style="margin:0 0 0.3em; font-style:italic;">
      International Conference on Learning Representations <span class="small-caps"><span style="font-style:normal;">(</span>iclr<span style="font-style:normal; margin:0 0.025em;">)</span></span>
    </p>

    <p style="margin-bottom:0; margin-top:-0.8em; font-size: 1.0rem">
      Jonathan Gordon†, Wessel P. Bruinsma†, <span class="sans">Andrew Y.K. Foong</span>,
      James Requeima, Yann Dubois, and Richard E. Turner
    </p>

    <p class="text-justify">
    This paper introduces the Convolutional Conditional Neural Process (Conv<span class="small-caps">cnp</span>), a neural-network alternative to Gaussian processes, designed for reliable predictions when data is scarce or uncertainty matters. By incorporating translation symmetry, Conv<span class="small-caps">cnp</span>s accurately capture patterns in structured data, such as images or time series, and provides meaningful uncertainty estimates even on tasks it hasn’t encountered before.
    </p>

    <details style="margin-top:0.2em;">
      <summary class="details-summary" style="cursor:pointer; margin-top:-0.8em; font-size:0.82rem; line-height:1.2;">
  <span class="small-caps" style="font-size:1.0rem; line-height:1.2;">abstract</span>
</summary>
      <p style="margin-top:0.4em;" class="text-justify">
        We introduce the Convolutional Conditional Neural Process (Conv<span class="small-caps">cnp</span>), a new member of the Neural Process family that models translation equivariance in the data. Translation equivariance is an important inductive bias for many learning problems including time series modeling, spatial data, and images. The model embeds data sets into an infinite-dimensional function space as opposed to a finite-dimensional vector space. To formalize this notion, we extend the theory of neural representations of sets to include functional representations, and demonstrate that any translation-equivariant embedding can be represented using a convolutional deep set. We evaluate Conv<span class="small-caps">cnp</span>s in several settings, demonstrating that they achieve state-of-the-art performance compared to existing <span class="small-caps">np</span>s. We demonstrate that building in translation equivariance enables zero-shot generalization to challenging, out-of-domain tasks.
      </p>
    </details>
  </div>
</div>


<!-- Paper -->
<div style="display:flex; align-items:flex-start; gap:0.8em; margin-bottom:2em;">

  <!-- Square thumbnail -->
  <img src="/assets/images/publications/expressiveness-banner.png"
       alt="bnn figure"
       width="50" height="50" style="width:50px; height:50px; object-fit:cover; border-radius:6px; flex-shrink:0; margin-top: 6px;">

  <!-- Text content -->
  <div class="entry-body">
    <h3 style="margin:0 0 0.0em 0;">
      <a id="expressiveness" class="anchor-offset"></a>
      <a href="https://arxiv.org/abs/1909.00719">
        On the Expressiveness of Approximate Inference in Bayesian Neural Networks
      </a>
    </h3>

    <p style="margin:0 0 0.3em; font-style:italic;">
      Neural Information Processing Systems <span class="small-caps" style="font-style:normal;">(</span><span class="small-caps">n</span>eur<span class="small-caps" style="padding-left: 0.03em;">ips</span><span class="small-caps" style="font-style:normal; padding-left: 0.03em;">)</span>
    </p>

    <p style="margin-bottom:0; margin-top:-0.8em; font-size:1.0rem">
      <span class="sans">Andrew Y.K. Foong</span>†, David R. Burt†, Yingzhen Li, Richard E. Turner
    </p>

    <p class="text-justify">
    This paper explores critical limitations of commonly-used approximation methods in Bayesian neural networks <span class="small-caps">(bnn</span>s<span class="small-caps">)</span>, highlighting cases where these methods fail to represent uncertainty accurately. It reveals that although deeper networks theoretically overcome some limitations, problems persist in practice, emphasizing the need for caution when using approximate inference to obtain reliable uncertainty estimates from <span class="small-caps">bnn</span>s.
    </p>

    <details style="margin-top:0.2em;">
      <summary class="details-summary" style="cursor:pointer; margin-top:-0.8em; font-size:0.82rem; line-height:1.2;">
  <span class="small-caps" style="font-size:1.0rem; line-height:1.2;">abstract</span>
</summary>
      <p style="margin-top:0.4em;" class="text-justify">
        While Bayesian neural networks <span class="small-caps">(bnn</span>s<span class="small-caps">)</span> hold the promise of being flexible, well-calibrated statistical models, inference often requires approximations whose consequences are poorly understood. We study the quality of common variational methods in approximating the Bayesian predictive distribution. For single-hidden layer <span class="small-caps">r</span>e<span class="small-caps">lu</span> <span class="small-caps">bnn</span>s, we prove a fundamental limitation in function-space of two of the most commonly used distributions defined in weight-space: mean-field Gaussian and Monte Carlo dropout. We find there are simple cases where neither method can have substantially increased uncertainty in between well-separated regions of low uncertainty. We provide strong empirical evidence that exact inference does not have this pathology, hence it is due to the approximation and not the model. In contrast, for deep networks, we prove a universality result showing that there exist approximate posteriors in the above classes which provide flexible uncertainty estimates. However, we find empirically that pathologies of a similar form as in the single-hidden layer case can persist when performing variational inference in deeper networks. Our results motivate careful consideration of the implications of approximate inference methods in <span class="small-caps">bnn</span>s.
      </p>
    </details>
  </div>
</div>


<div style="display:flex; align-items:flex-start; gap:1.2em; margin-bottom:0.5em;">
  <div style="margin-left: calc(50px + 0.8em);">
    <h2 style="margin:0;" class="pub-year">2019</h2>
  </div>
</div>


<!-- Paper -->
<div style="display:flex; align-items:flex-start; gap:0.8em; margin-bottom:2em;">

  <!-- Square thumbnail -->
  <img src="/assets/images/publications/inbetween-uncertainty-banner.png"
       alt="In-Between Uncertainty in Bayesian Neural Networks figure"
       width="50" height="50" style="width:50px; height:50px; object-fit:cover; border-radius:6px; flex-shrink:0; margin-top: 6px;">

  <!-- Text content -->
  <div class="entry-body">
    <h3 style="margin:0 0 0.3em 0;">
      <a id="in-between" class="anchor-offset"></a>
      <a href="https://arxiv.org/abs/1906.11537">
        <span style="display: inline-block;">“</span>In-Between” Uncertainty in Bayesian Neural Networks
      </a>
    </h3>

    <p style="margin:0 0 0.3em; font-style:italic;">
      <span class="small-caps">icml</span> Workshop on Uncertainty and Robustness in Deep Learning
    </p>

    <p style="margin-bottom:0; margin-top:-0.8em; font-size: 1.0rem">
      <span class="sans">Andrew Y.K. Foong</span>, Yingzhen Li, José Miguel Hernández-Lobato, and Richard E. Turner
    </p>

    <p class="text-justify">
    This paper identifies a critical flaw in how popular Bayesian neural network methods (like mean-field variational inference) estimate uncertainty, particularly when predicting outside known data regions. It shows that classical approaches, like the linearised Laplace approximation, handle such “in-between” uncertainty more reliably, improving trustworthiness in safety-critical applications.
    </p>

    <details style="margin-top:0.2em;">
      <summary class="details-summary" style="cursor:pointer; margin-top:-0.8em; font-size:0.82rem; line-height:1.2;">
  <span class="small-caps" style="font-size:1.0rem; line-height:1.2;">abstract</span>
</summary>
      <p style="margin-top:0.4em;" class="text-justify">
        We describe a limitation in the expressiveness of the predictive uncertainty estimate given by mean-field variational inference <span class="small-caps">(mfvi)</span>, a popular approximate inference method for Bayesian neural networks. In particular, <span class="small-caps">mfvi</span> fails to give calibrated uncertainty estimates in between separated regions of observations. This can lead to catastrophically overconfident predictions when testing on out-of-distribution data. Avoiding such overconfidence is critical for active learning, Bayesian optimisation and out-of-distribution robustness. We instead find that a classical technique, the linearised Laplace approximation, can handle “in-between” uncertainty much better for small network architectures.
      </p>
    </details>
  </div>
</div>


<hr class="hr-ghost">

<a id="talks" class="anchor-offset"></a>
<h1 id="talks">Talks</h1>

<div style="display:flex; align-items:flex-start; gap:1.2em; margin-bottom:0.5em;">
    <p style="margin:0; font-style: italic;" class="text-justify entry-body">
      A collection of my publicly available presentations and slide decks.
    </p>
</div>


<div style="display:flex; align-items:flex-start; gap:1.2em; margin-bottom:1em;">
  <div style="margin-left: calc(50px + 0.8em);">
    <h2 style="margin:0;" class="pub-year">2026</h2>
  </div>
</div>



<a id="advanced-machine-learning" class="anchor-offset"></a>

<div style="margin-bottom: 2em;">
  <div style="display:flex; align-items:flex-start; gap:0.8em;">
    <img src="/assets/images/talks/advanced-machine-learning-diffusion.png"
         alt=""
         width="50" height="50" style="width:50px; height:50px; object-fit:cover; border-radius:6px; flex-shrink:0; margin-top:6px;">
    <div class="entry-body">
      <h3 style="margin-top:0; margin-bottom:0.1em;">
        Advanced Machine Learning: Modern Generative Models
      </h3>
      <span class="small-caps">mayo clinic radiation oncology physics lectures</span>
      <p style="margin-top:0.6em;" class="text-justify">
        This lecture introduces generative models through variational autoencoders and the probabilistic ideas behind them. It then explains how diffusion models learn to generate data by reversing a gradual noising process.
        View the <a href="/files/Advanced_Machine_Learning_Updated_Presentation.pdf" target="_blank">slides</a>.
      </p>
    </div>
  </div>
</div>

<a id="intro-to-dl" class="anchor-offset"></a>

<div style="margin-bottom: 2em;">
  <div style="display:flex; align-items:flex-start; gap:0.8em;">
    <img src="/assets/images/talks/intro-to-dl.png"
         alt="Icon"
         width="50" height="50" style="width:50px; height:50px; object-fit:cover; border-radius:6px; flex-shrink:0; margin-top:6px;">
    <div class="entry-body">
      <h3 style="margin-top:0; margin-bottom:0.1em;">
        Introduction to Deep Learning
      </h3>
      <span class="small-caps">mayo clinic lecture series</span>
      <p style="margin-top:0.6em;" class="text-justify">
        A ten-lecture course designed for clinicians and medical physicists at the Mayo Clinic. More accessible than a standard deep learning course – building up from vectors and linear regression – but more detailed and technically up-to-date than most healthcare-focused <span class="small-caps">ai</span> curricula, with modern topics including self-attention, <span class="small-caps">rlhf</span>, byte-pair encoding, <span class="small-caps">rag</span>, and agents.
      </p>
    </div>
  </div>

  <div style="margin-top:0.0em; margin-left: calc(50px + 0.8em);">
    <div style="display:flex; align-items:baseline; gap:0.5em; margin-bottom:0.25em;">
      <span style="min-width:1.6em; text-align:right; flex-shrink:0; opacity:0.5;">1.</span>
      <a href="/files/intro_to_deep_learning/lecture1_background.pdf" target="_blank">Background <span class="amp">&amp;</span> Linear Regression</a>
    </div>
    <div style="display:flex; align-items:baseline; gap:0.5em; margin-bottom:0.25em;">
      <span style="min-width:1.6em; text-align:right; flex-shrink:0; opacity:0.5;">2.</span>
      <a href="/files/intro_to_deep_learning/lecture2_single_neurons.pdf" target="_blank">From Single Neurons to Neural Networks</a>
    </div>
    <div style="display:flex; align-items:baseline; gap:0.5em; margin-bottom:0.25em;">
      <span style="min-width:1.6em; text-align:right; flex-shrink:0; opacity:0.5;">3.</span>
      <a href="/files/intro_to_deep_learning/lecture3_generalization.pdf" target="_blank">Generalization <span class="amp">&amp;</span> Learning Algorithms</a>
    </div>
    <div style="display:flex; align-items:baseline; gap:0.5em; margin-bottom:0.25em;">
      <span style="min-width:1.6em; text-align:right; flex-shrink:0; opacity:0.5;">4.</span>
      <a href="/files/intro_to_deep_learning/lecture4_imagedata.pdf" target="_blank">Image Data</a>
    </div>
    <div style="display:flex; align-items:baseline; gap:0.5em; margin-bottom:0.25em;">
      <span style="min-width:1.6em; text-align:right; flex-shrink:0; opacity:0.5;">5.</span>
      <a href="/files/intro_to_deep_learning/lecture5_cnns.pdf" target="_blank">Convolutional Neural Networks</a>
      <span>(<span style="font-style:italic;">slides by Thomas Tavolara</span>)</span>
    </div>
    <div style="display:flex; align-items:baseline; gap:0.5em; margin-bottom:0.25em;">
      <span style="min-width:1.6em; text-align:right; flex-shrink:0; opacity:0.5;">6.</span>
      <a href="/files/intro_to_deep_learning/lecture6_unets.pdf" target="_blank">U-Nets</a>
    </div>
    <div style="display:flex; align-items:baseline; gap:0.5em; margin-bottom:0.25em;">
      <span style="min-width:1.6em; text-align:right; flex-shrink:0; opacity:0.5;">7.</span>
      <a href="/files/intro_to_deep_learning/lecture7_language.pdf" target="_blank">Deep Learning for Language</a>
    </div>
    <div style="display:flex; align-items:baseline; gap:0.5em; margin-bottom:0.25em;">
      <span style="min-width:1.6em; text-align:right; flex-shrink:0; opacity:0.5;">8.</span>
      <a href="/files/intro_to_deep_learning/lecture8_assistants.pdf" target="_blank">Turning LLMs into Assistants</a>
    </div>
    <div style="display:flex; align-items:baseline; gap:0.5em; margin-bottom:0.25em;">
      <span style="min-width:1.6em; text-align:right; flex-shrink:0; opacity:0.5;">9.</span>
      <a href="/files/intro_to_deep_learning/lecture9_rag.pdf" target="_blank">Retrieval-Augmented Generation and Agents</a>
    </div>
    <div style="display:flex; align-items:baseline; gap:0.5em;">
      <span style="min-width:1.6em; text-align:right; flex-shrink:0; opacity:0.5;">10.</span>
      <a href="/files/intro_to_deep_learning/lecture10_transformers.pdf" target="_blank">Transformers</a>
    </div>
  </div>
</div>


<div style="margin-bottom: 2em;">
  <div style="display:flex; align-items:flex-start; gap:0.8em;">
    <img src="/assets/images/talks/harvard.png"
     alt="Icon"
     width="50" height="50" style="width: 50px; height: 50px; object-fit: cover; border-radius: 6px; flex-shrink: 0; margin-top: 6px;">

    <div class="entry-body">
      <h3 style="margin-top: 0em; margin-bottom: 0.1em;">
        Cancer Recurrence Prediction: a Multimodal Deep Learning Approach
      </h3>

      <span class="small-caps">
        Harvard Health Data Science Master’s Course Guest Lecture
      </span>

      <p style="margin-top: 0.6em;" class="text-justify">
        Delivered a guest lecture in Harvard’s Health Data Science master’s program with <a href="https://scholar.google.com/citations?user=bV4XHocAAAAJ&hl=en" target="_blank" rel="noopener noreferrer">Shashank Yadav</a> on cancer recurrence prediction using multimodal deep learning, highlighting work developed at the Mayo Clinic. The lecture covered integrating clinical and pathology data, and modern deep learning approaches to predict time-to-event outcomes in oncology. View the <a href="../files/harvard_guest_lecture.pdf" target="_blank">slides</a>.
      </p>
    </div>
  </div>
</div>

<div style="margin-bottom: 2em;">
  <div style="display:flex; align-items:flex-start; gap:0.8em;">
    <img src="/assets/images/talks/cme.png"
     alt="Icon"
     width="50" height="50" style="width: 50px; height: 50px; object-fit: cover; border-radius: 6px; flex-shrink: 0; margin-top: 6px;">

    <div class="entry-body">
      <a id="practical-applications-ai" class="anchor-offset"></a>
      <h3 style="margin-top: 0em; margin-bottom: 0.1em;">
        Practical Applications of <span class="small-caps">ai</span> at Mayo Clinic
      </h3>

      <span class="small-caps">
        continuing medical education online course
      </span>

      <p style="margin-top: 0.6em;" class="text-justify">
      Contributed a lecture on <em>The <span class="small-caps">abc</span>s of <span class="small-caps">ai</span></em> to Mayo Clinic’s online <span class="small-caps">cme</span> course <em>Practical Applications of <span class="small-caps">ai</span> at Mayo Clinic</em>, which provides role-specific training on integrating <span class="small-caps">ai</span> into clinical care, research, education, and operations. The course equips healthcare professionals with practical frameworks and real-world examples to support informed adoption and responsible use of <span class="small-caps">ai</span> in healthcare settings. Sign up <a href="https://ce.mayo.edu/online-education/content/practical-applications-ai-mayo-clinic-online-course#group-tabs-node-course-default1" target="_blank" rel="noopener noreferrer">here</a>.
      </p>
    </div>
  </div>
</div>

<a id="survival-analysis" class="anchor-offset"></a>

<div style="margin-bottom: 2em;">
  <div style="display:flex; align-items:flex-start; gap:0.8em;">
    <img src="/assets/images/talks/survival.png"
     alt="Icon"
     width="50" height="50" style="width: 50px; height: 50px; object-fit: cover; border-radius: 6px; flex-shrink: 0; margin-top: 6px;">

    <div class="entry-body">
      <h3 style="margin-top: 0em; margin-bottom: 0.1em;">
        Survival Analysis for Healthcare Data: From Cox Models to Deep Learning
      </h3>

      <span class="small-caps">
        mayo clinic platform accelerate education session
      </span>

      <p style="margin-top: 0.6em;" class="text-justify">
        Censored time-to-event data is ubiquitous in machine learning for healthcare. This lecture provides an introduction to survival analysis from a probabilistic, likelihood-first perspective, covering the classical Cox proportional hazards model as well as modern deep learning approaches. View the <a href="../files/Survival_Analysis_Slides.pdf" target="_blank">slides</a>.
      </p>

      <div style="aspect-ratio: 16 / 9; width: 100%;">
        <iframe src="https://www.youtube.com/embed/N0f88WYju0M?si=RbfTzNpab21GIvQk"
          title="YouTube video player"
          style="width: 100%; height: 100%; border: none;"
          allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
          referrerpolicy="strict-origin-when-cross-origin"
          allowfullscreen>
        </iframe>
      </div>
    </div>
  </div>
</div>



<div style="display:flex; align-items:flex-start; gap:1.2em; margin-bottom:1em; margin-top:3em;">
  <div style="margin-left: calc(50px + 0.8em);">
    <h2 style="margin:0;" class="pub-year">2025</h2>
  </div>
</div>


<div style="margin-bottom: 2em;">
  <div style="display:flex; align-items:flex-start; gap:0.8em;">
    <img src="/assets/images/talks/psa.png"
     alt="Icon"
     width="50" height="50" style="width: 50px; height: 50px; object-fit: cover; border-radius: 6px; flex-shrink: 0; margin-top: 6px;">

    <div class="entry-body">
      <h3 style="margin-top: 0em; margin-bottom: 0.1em;">
        PSA Control Tower
      </h3>

      <span class="small-caps">
        mayo clinic vibe summit
      </span>

      <p style="margin-top: 0.6em;" class="text-justify">
        The <span class="small-caps">psa</span> Control Tower creates a unified dashboard that uses <span class="small-caps">ai</span> to predict prostate cancer recurrence sooner. This short talk explains the need for a new approach to prostate cancer management as our society ages, and how our team is using machine learning to address the problem.
      </p>

      <div style="aspect-ratio: 16 / 9; width: 100%;">
        <iframe src="https://www.youtube.com/embed/_JEeotclWu4?si=B8uxgEn9iikksUt7"
          title="YouTube video player"
          style="width: 100%; height: 100%; border: none;"
          allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
          referrerpolicy="strict-origin-when-cross-origin"
          allowfullscreen>
        </iframe>
      </div>
    </div>
  </div>
</div>

<div style="margin-bottom: 2em;">
  <div style="display:flex; align-items:flex-start; gap:0.8em;">
    <img src="/assets/images/talks/ai_safety.png"
     alt="Icon"
     width="50" height="50" style="width: 50px; height: 50px; object-fit: cover; border-radius: 6px; flex-shrink: 0; margin-top: 6px;">

    <div class="entry-body">
      <h3 style="margin-top: 0em; margin-bottom: 0.1em;">
        AI in the Clinic: What Could Go Wrong, and How We Can Catch It
      </h3>

      <span class="small-caps">
        mayo clinic quality <span class="amp">&amp;</span> safety grand rounds
      </span>

      <p style="margin-top: 0.6em;" class="text-justify">
        This talk explores case studies of past <span class="small-caps">ai</span> implementation failures in healthcare and how we can avoid them in the future. I provide general principles for how to think through a rational approach to the enormous opportunities, but also risks, that <span class="small-caps">ai</span> in healthcare poses. View the <a href="../files/AI_Safety_Slides.pdf" target="_blank">slides</a>.
      </p>
    </div>
  </div>
</div>

<a id="bioemu-talk" class="anchor-offset"></a>

<div style="margin-bottom: 2em;">
  <div style="display:flex; align-items:flex-start; gap:0.8em;">
    <img src="/assets/images/talks/bmb-seminar.png"
     alt="Icon"
     width="50" height="50" style="width: 50px; height: 50px; object-fit: cover; border-radius: 6px; flex-shrink: 0; margin-top: 6px;">

    <div class="entry-body">
      <h3 style="margin-top: 0em; margin-bottom: 0.1em;">
        Scalable Emulation of Protein Equilibrium Ensembles with Generative Deep Learning
      </h3>

      <span class="small-caps">
        mayo clinic biochemistry <span class="amp">&amp;</span> molecular biology seminar series
      </span>

      <p style="margin-top: 0.6em;" class="text-justify">
        This talk provides an introduction to <a href="#">BioEmu</a>, starting with AlphaFold and the deep learning revolution in protein structure, to the necessity of dynamics and conformational change prediction. I describe the training data, model architecture and capabilities of BioEmu. View the <a href="../files/bmb-seminar.pdf" target="_blank">slides</a>.
      </p>

      <div style="aspect-ratio: 16 / 9; width: 100%;">
        <iframe src="https://www.youtube.com/embed/e38r-xW2lM0?si=qGEO93bOMMZ7I4QE"
          title="YouTube video player"
          style="width: 100%; height: 100%; border: none;"
          allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
          referrerpolicy="strict-origin-when-cross-origin"
          allowfullscreen>
        </iframe>
      </div>
    </div>
  </div>
</div>



<div style="margin-bottom: 2em;">
  <div style="display:flex; align-items:flex-start; gap:0.8em;">
    <img src="/assets/images/talks/lunch-and-learn.png"
     alt="Icon"
     width="50" height="50" style="width: 50px; height: 50px; object-fit: cover; border-radius: 6px; flex-shrink: 0; margin-top: 6px;">

    <div class="entry-body">
      <h3 style="margin-top: 0em; margin-bottom: 0.1em;">
        Reading Clinical Notes with AI: Building an Effective System
      </h3>

      <span class="small-caps">
        mayo clinic ai lunch <span class="amp">&amp;</span> learn series
      </span>

      <p style="margin-top: 0.6em;" class="text-justify">
        Enormous volumes of clinical data are stored in free-text clinical notes that cannot be queried or statistically analyzed without painstaking human review. This <span style="font-style: italic;">dark data</span> can now be accessed at scale using large language models. This talk, delivered to clinicians, explains best practices for building reliable workflows to extract this data. Watch the <a href="https://mssvideoupload.mayo.edu/media/1_3taf2gcw" target="_blank">video</a>. View the <a href="../files/AI_lunch_and_learn_backup.pdf" target="_blank">slides</a>.
      </p>
    </div>
  </div>
</div>

<div style="margin-bottom: 2em;">
  <div style="display:flex; align-items:flex-start; gap:0.8em;">
    <img src="/assets/images/talks/ai-selective-course.png"
     alt="Icon"
     width="50" height="50" style="width: 50px; height: 50px; object-fit: cover; border-radius: 6px; flex-shrink: 0; margin-top: 6px;">

    <div class="entry-body">
      <h3 style="margin-top: 0em; margin-bottom: 0.1em;">
        The Emergence of AI in Healthcare
      </h3>

      <span class="small-caps">
        mayo clinic ai selective course
      </span>

      <p style="margin-top: 0.6em;" class="text-justify">
        This lecture – the first in a selective course delivered to students at the Mayo Clinic – provides a concise introduction to deep learning, explaining gradient descent, and how large language models are trained and generate text. View the <a href="../files/AI-Selective-Course.pdf" target="_blank">slides</a>.
      </p>
    </div>
  </div>
</div>


<a id="ai-from-scratch" class="anchor-offset"></a>

<div style="margin-bottom: 2em;">
  <div style="display:flex; align-items:flex-start; gap:0.8em;">
    <img src="/assets/images/talks/ai-from-scratch.png"
     alt="Icon"
     width="50" height="50" style="width: 50px; height: 50px; object-fit: cover; border-radius: 6px; flex-shrink: 0; margin-top: 6px;">

    <div class="entry-body">
      <h3 style="margin-top: 0; margin-bottom: 0.1em;">
        Understanding AI from Scratch
      </h3>

      <span class="small-caps">
        mayo clinic lecture series
      </span>

      <p style="margin-top: 0.6em;" class="text-justify">
        I designed this six-part series to help clinicians at the Mayo Clinic with no prior <span class="small-caps">ai</span> experience understand deep learning from first principles. View the <a href="../files/Understanding_AI_from_Scratch.pdf" target="_blank">slides</a>.
      </p>

      <p class="hanging-indent text-justify" style="margin-top: 0.6em;">
        <span style="display:inline; text-indent:0; padding-left:0;">
          <span class="small-caps">lectures 1</span> <span class="small-caps">&amp;</span> <span class="small-caps">2</span>
          cover deep learning from the ground up, from linear regression and gradient descent to neural networks, overfitting, and generalization.
        </span>
      </p>

      <p style="margin-top: 0.6em;" class="hanging-indent text-justify">
        <span style="display:inline; text-indent:0; padding-left:0;">
          <span class="small-caps">lectures 3</span> <span class="small-caps">&amp;</span> <span class="small-caps">4</span>
          explain what convolutional neural networks are and how they can be used to understand images.
        </span>
      </p>

      <p style="margin-top: 0.6em;" class="hanging-indent text-justify">
        <span style="display:inline; text-indent:0; padding-left:0;">
          <span class="small-caps">lectures 5</span> <span class="small-caps">&amp;</span> <span class="small-caps">6</span>
          explain how Chat<span class="small-caps">gpt</span> works, how it was made, and how prompting and retrieval-augmented generation <span class="small-caps">(rag)</span> can increase accuracy.
        </span>
      </p>

    </div>
  </div>

  <!-- Thumbnail Grid: aligned with text block, centered within it -->
  <div style="
    margin-top: 1.5em;
    margin-left: calc(50px + 0.8em);
    max-width: calc(100% - 50px - 0.8em);
    display: flex;
    flex-wrap: wrap;
    gap: 30px;
    justify-content: center;
  ">

    <!-- Lecture blocks -->
    <div style="text-align: center; width: 200px;">
      <a href="https://mssvideoupload.mayo.edu/playlist/dedicated/1_uq8gpkab/1_rhvbtb46" target="_blank">
        <img src="/assets/lectures/lecture1-thumb.jpg" alt="Lecture 1 thumbnail" style="width: 100%; border-radius: 8px;">
      </a>
      <div style="margin-top: 0.5em; font-size: 1.0em;">
        <span class="small-caps">lecture 1</span> <br> <span style="font-style: italic">What is Deep Learning?</span>
      </div>
    </div>

    <div style="text-align: center; width: 200px;">
      <a href="https://mssvideoupload.mayo.edu/playlist/dedicated/1_uq8gpkab/1_xbkcrbjs" target="_blank">
        <img src="/assets/lectures/lecture2-thumb.jpg" alt="Lecture 2 thumbnail" style="width: 100%; border-radius: 8px;">
      </a>
      <div style="margin-top: 0.5em; font-size: 1.0em;">
        <span class="small-caps">lecture 2</span> <br> <span style="font-style: italic">From Single Neurons to Neural Networks</span>
      </div>
    </div>

    <div style="text-align: center; width: 200px;">
      <a href="https://mssvideoupload.mayo.edu/playlist/dedicated/1_uq8gpkab/1_2q24t2cy" target="_blank">
        <img src="/assets/lectures/lecture3-thumb.jpg" alt="Lecture 3 thumbnail" style="width: 100%; border-radius: 8px;">
      </a>
      <div style="margin-top: 0.5em; font-size: 1.0em;">
        <span class="small-caps">lecture 3</span> <br><span style="font-style: italic"><span class="small-caps">ai</span> for Imaging</span>
      </div>
    </div>

    <div style="text-align: center; width: 200px;">
      <a href="https://mssvideoupload.mayo.edu/playlist/dedicated/1_uq8gpkab/1_4m5awnik" target="_blank">
        <img src="/assets/lectures/lecture4-thumb.jpg" alt="Lecture 4 thumbnail" style="width: 100%; border-radius: 8px;">
      </a>
      <div style="margin-top: 0.5em; font-size: 1.0em;">
        <span class="small-caps">lecture 4</span> <br><span style="font-style: italic">Practical <span class="small-caps">ai</span> for Imaging</span>
      </div>
    </div>

    <div style="text-align: center; width: 200px;">
      <a href="https://mssvideoupload.mayo.edu/playlist/dedicated/1_uq8gpkab/1_h9wwrlo9" target="_blank">
        <img src="/assets/lectures/lecture5-thumb.jpg" alt="Lecture 5 thumbnail" style="width: 100%; border-radius: 8px;">
      </a>
      <div style="margin-top: 0.5em; font-size: 1.0em;">
        <span class="small-caps">lecture 5</span> <br><span style="font-style: italic">How Does Chat<span class="small-caps">gpt</span> Work?</span>
      </div>
    </div>

    <div style="text-align: center; width: 200px;">
      <a href="https://mssvideoupload.mayo.edu/playlist/dedicated/1_uq8gpkab/1_euus6hqk" target="_blank">
        <img src="/assets/lectures/lecture6-thumb.jpg" alt="Lecture 6 thumbnail" style="width: 100%; border-radius: 8px;">
      </a>
      <div style="margin-top: 0.5em; font-size: 1.0em;">
        <span class="small-caps">lecture 6</span> <br><span style="font-style: italic">Prompting Chat<span class="small-caps">gpt</span></span>
      </div>
    </div>

  </div>
</div>





<div style="display:flex; align-items:flex-start; gap:1.2em; margin-bottom:1em;">
  <div style="margin-left: calc(50px + 0.8em);">
    <h2 style="margin:0;" class="pub-year">2023</h2>
  </div>
</div>



<div style="margin-bottom: 2em;">
  <div style="display:flex; align-items:flex-start; gap:0.8em;">
    <img src="/assets/images/publications/timewarp-banner.png"
     alt="Icon"
     width="50" height="50" style="width: 50px; height: 50px; object-fit: cover; border-radius: 6px; flex-shrink: 0; margin-top: 6px;">

    <div class="entry-body">
      <a id="timewarp-reading-group" class="anchor-offset"></a>
      <h3 style="margin-top: 0em; margin-bottom: 0.1em;">
        Timewarp: Transferable Acceleration of Molecular Dynamics by Learning Time-Coarsened Dynamics
      </h3>

      <span class="small-caps">
        online reading group presentation
      </span>

      <p style="margin-top: 0.6em;" class="text-justify">
        Co-first author <a href="https://www.mi.fu-berlin.de/en/math/groups/ai4s/staff/klein/index.html" target="_blank" rel="noopener noreferrer">Leon Klein</a> and I presented our <span class="small-caps">n</span>eur<span class="small-caps" style="padding-left: 0.03em;">ips</span> 2023 spotlight paper on using deep learning to accelerate molecular dynamics simulation at two online reading groups.
      </p>
    </div>
  </div>

  <div style="margin-top: 1em; margin-left: calc(50px + 0.8em); max-width: calc(100% - 50px - 0.8em);">
    <div style="aspect-ratio: 16 / 9; width: 100%;">
      <iframe
        src="https://www.youtube.com/embed/4rtT-hE9Xqo?si=tfpzjzFw9n-gbMp_"
        title="YouTube video player"
        style="width: 100%; height: 100%; border: none;"
        allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
        referrerpolicy="strict-origin-when-cross-origin"
        allowfullscreen>
      </iframe>
    </div>
    <div style="font-style: italic; margin-top: 0.4em; text-align: center;">
      Learning on Graphs and Geometry 
      <span class="small-caps"><span style="font-style:normal;">(</span>l</span>o<span class="small-caps">gg<span style="font-style:normal; padding-left: 0.05em;">)</span></span>
    </div>
  </div>

  <div style="margin-top: 2em; margin-left: calc(50px + 0.8em); max-width: calc(100% - 50px - 0.8em);">
    <div style="aspect-ratio: 16 / 9; width: 100%;">
      <iframe 
        src="https://www.youtube.com/embed/fD_1V5HgGTQ"
        title="YouTube video player"
        style="width: 100%; height: 100%; border: none;"
        allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
        referrerpolicy="strict-origin-when-cross-origin"
        allowfullscreen>
      </iframe>
    </div>
    <div style="font-style: italic; margin-top: 0.4em; text-align: center;">
      Molecular Modeling and Drug Discovery 
      <span style="font-style:normal;">(</span><span class="small-caps">m</span>2<span class="small-caps">d</span>2<span class="small-caps"></span><span style="font-style:normal; padding-left: 0.05em;">)</span>
    </div>
  </div>
</div>



<div style="display:flex; align-items:flex-start; gap:1.2em; margin-bottom:1em;">
  <div style="margin-left: calc(50px + 0.8em);">
    <h2 style="margin:0;" class="pub-year">2021</h2>
  </div>
</div>



<div style="margin-bottom: 2em;">
  <div style="display:flex; align-items:flex-start; gap:0.8em;">
    <img src="/assets/images/talks/pac-bayes.png"
     alt="Icon"
     width="50" height="50" style="width: 50px; height: 50px; object-fit: cover; border-radius: 6px; flex-shrink: 0; margin-top: 6px;">

    <div class="entry-body">
      <a id="intro-pac-bayes" class="anchor-offset"></a>
      <h3 style="margin-top: 0em; margin-bottom: 0.1em;">
        An Introduction to PAC-Bayes
      </h3>

      <span class="small-caps">
        cambridge machine learning reading group
      </span>

      <p style="margin-top: 0.6em;" class="text-justify">
        I gave an introductory talk on the statistical learning framework and <span class="small-caps">pac</span>-Bayes with <a href="https://davidrburt.github.io/" target="_blank" rel="noopener noreferrer">David Burt</a> and <a href="https://javierantoran.github.io/about/" target="_blank" rel="noopener noreferrer">Javier Antoran</a>. View the <a href="../files/pac_bayes_reading_group.pdf" target="_blank">slides</a>.
      </p>
    </div>
  </div>

  <div style="margin-top: 1em; margin-left: calc(50px + 0.8em); max-width: calc(100% - 50px - 0.8em);">
    <div style="aspect-ratio: 16 / 9; width: 100%;">
      <iframe 
        src="https://www.youtube.com/embed/t5GBuBD0ibc"
        title="YouTube video player"
        style="width: 100%; height: 100%; border: none;"
        allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
        referrerpolicy="strict-origin-when-cross-origin"
        allowfullscreen>
      </iframe>
    </div>
  </div>
</div>



<div style="margin-bottom: 2em;">
  <div style="display:flex; align-items:flex-start; gap:0.8em;">
    <img src="/assets/images/talks/oxford.png"
     alt="Icon"
     width="50" height="50" style="width: 50px; height: 50px; object-fit: cover; border-radius: 6px; flex-shrink: 0; margin-top: 6px;">

    <div class="entry-body">
      <a id="bnn-joint-talk" class="anchor-offset"></a>
      <h3 style="margin-top: 0em; margin-bottom: 0.1em;">
        Understanding Approximate Inference in Bayesian Neural Networks
      </h3>

      <span class="small-caps">
        joint talk with oxford university
      </span>

      <p style="margin-top: 0.6em;" class="text-justify">
        I gave a talk on my <a href="https://arxiv.org/abs/1909.00719" target="_blank" rel="noopener noreferrer"><span class="small-caps">n</span>eur<span class="small-caps" style="padding-left: 0.03em;">ips</span> 2020 paper</a> on approximate inference in Bayesian neural networks, with an accompanying talk by <a href="https://sebastianfarquhar.com/" target="_blank" rel="noopener noreferrer">Sebastian Farquhar</a> of the University of Oxford. Our talks present different perspectives on the effectiveness of the mean-field approximation in these models. View the <a href="../files/BNNs_talk.pdf" target="_blank">slides</a>.
      </p>
    </div>
  </div>

  <div style="margin-top: 1em; margin-left: calc(50px + 0.8em); max-width: calc(100% - 50px - 0.8em);">
    <div style="aspect-ratio: 16 / 9; width: 100%;">
      <iframe 
        src="https://www.youtube.com/embed/BJTkLxSQrHI"
        title="YouTube video player"
        style="width: 100%; height: 100%; border: none;"
        allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
        referrerpolicy="strict-origin-when-cross-origin"
        allowfullscreen>
      </iframe>
    </div>
  </div>
</div>



<div style="display:flex; align-items:flex-start; gap:1.2em; margin-bottom:1em;">
  <div style="margin-left: calc(50px + 0.8em);">
    <h2 style="margin:0;" class="pub-year">2020</h2>
  </div>
</div>


<div style="margin-bottom: 4em;">
  <div style="display:flex; align-items:flex-start; gap:0.8em;">
    <img src="/assets/images/publications/expressiveness-banner.png"
     alt="Icon"
     width="50" height="50" style="width: 50px; height: 50px; object-fit: cover; border-radius: 6px; flex-shrink: 0; margin-top: 6px;">

    <div class="entry-body">
      <h3 style="margin-top: 0em; margin-bottom: 0.1em;">
        On the Expressiveness of Approximate Inference in Bayesian Neural Networks
      </h3>

      <span class="small-caps">
        presentation at neurips conference
      </span>

      <p style="margin-top: 0.6em;" class="text-justify">
        A short video describing my paper on flaws in uncertainty estimation when using common approximate Bayesian neural network inference methods.
      </p>
    </div>
  </div>

  <div class="embed-wrapper" style="position: relative; aspect-ratio: 16 / 9; width: 100%; margin-top: 1em; margin-left: calc(50px + 0.8em); max-width: calc(100% - 50px - 0.8em);">
    <div id="presentation-embed-38937338"
        style="position: absolute; top: 0; left: 0; width: 100%; height: 100%;">
    </div>
  </div>

  <script src="https://slideslive.com/embed_presentation.js"></script>
  <script>
    var embedBNN = new SlidesLiveEmbed("presentation-embed-38937338", {
      presentationId: "38937338",
      autoPlay: false,
      verticalEnabled: false,
    });
  </script>
</div>

<div style="margin-bottom: 4em;">
  <div style="display:flex; align-items:flex-start; gap:0.8em;">
    <img src="/assets/images/publications/convnp-banner.png"
     alt="Icon"
     width="50" height="50" style="width: 50px; height: 50px; object-fit: cover; border-radius: 6px; flex-shrink: 0; margin-top: 6px;">

    <div class="entry-body">
      <h3 style="margin-top: 0em; margin-bottom: 0.1em;">
        Meta-learning Stationary Stochastic Process Prediction with Convolutional Neural Processes
      </h3>

      <span class="small-caps">
        presentation at neurips conference
      </span>

      <p style="margin-top: 0.6em;" class="text-justify">
        A short video explaining my paper on neural processes, a deep learning alternative to Gaussian processes for regression problems with uncertainty.
      </p>
    </div>
  </div>

  <div class="embed-wrapper" style="position: relative; aspect-ratio: 16 / 9; width: 100%; margin-top: 1em; margin-left: calc(50px + 0.8em); max-width: calc(100% - 50px - 0.8em);">
    <div id="presentation-embed-38937329"
        style="position: absolute; top: 0; left: 0; width: 100%; height: 100%;">
    </div>
  </div>

  <script>
    var embedConvNP = new SlidesLiveEmbed("presentation-embed-38937329", {
      presentationId: "38937329",
      autoPlay: false,
      verticalEnabled: false,
    });
  </script>
</div>

<div style="display:flex; align-items:flex-start; gap:0.8em; margin-bottom:2em;">
    <img src="/assets/images/blogs/npf-icon.png"
     alt="Icon"
     width="50" height="50" style="width: 50px; height: 50px; object-fit: cover; border-radius: 6px; flex-shrink: 0; margin-top: 6px;">

  <div class="entry-body">
    <h3 style="margin-top: 0em; margin-bottom: 0.1em;">
      Neural Processes
    </h3>

    <span class="small-caps">
      cambridge machine learning reading group
    </span>

    <p style="margin-top: 0.6em;" class="text-justify">
      A reading group talk given with <a href="https://twitter.com/sebastian_ober?lang=en" target="_blank" rel="noopener noreferrer">Sebastian Ober</a> and Stratis Markou, introducing various neural processes and covering much of the material in <a href="https://yanndubs.github.io/Neural-Process-Family/text/Intro.html" target="_blank" rel="noopener noreferrer">this blog post</a>. View the <a href="../files/nps_reading_group.pdf" target="_blank">slides</a>.
    </p>
  </div>
</div>

<div style="display:flex; align-items:flex-start; gap:0.8em; margin-bottom:2em;">
    <img src="/assets/images/talks/bdl.png"
     alt="Icon"
     width="50" height="50" style="width: 50px; height: 50px; object-fit: cover; border-radius: 6px; flex-shrink: 0; margin-top: 6px;">

  <div class="entry-body">
    <h3 style="margin-top: 0em; margin-bottom: 0.1em;">
      Recent Advances in Bayesian Deep Learning
    </h3>

    <span class="small-caps">
      cambridge machine learning reading group
    </span>

    <p style="margin-top: 0.6em;" class="text-justify">
      A reading group talk given with <a href="https://siddharthswaroop.github.io/" target="_blank" rel="noopener noreferrer">Siddharth Swaroop</a>, covering modern stochastic gradient Markov chain Monte Carlo <span class="small-caps">(sgmcmc)</span> and natural gradient variational inference methods for Bayesian deep learning. View the <a href="../files/Recent_Advances_in_Bayesian_Deep_Learning.pdf" target="_blank">slides</a>.
    </p>
  </div>
</div>


<div style="display:flex; align-items:flex-start; gap:1.2em; margin-bottom:1em;">
  <div style="margin-left: calc(50px + 0.8em);">
    <h2 style="margin:0;" class="pub-year">2019</h2>
  </div>
</div>

<div style="display:flex; align-items:flex-start; gap:0.8em; margin-bottom:2em;">
    <img src="/assets/images/publications/inbetween-uncertainty-banner.png"
     alt="Icon"
     width="50" height="50" style="width: 50px; height: 50px; object-fit: cover; border-radius: 6px; flex-shrink: 0; margin-top: 6px;">

  <div class="entry-body">
    <h3 style="margin-top: 0em; margin-bottom: 0.1em; text-indent: -0.47em;">
      “In-Between” Uncertainty in Bayesian Neural Networks
    </h3>

    <span class="small-caps">
      contributed talk, icml workshop on uncertainty in deep learning
    </span>

    <p style="margin-top: 0.6em;" class="text-justify">
      A contributed talk explaining my <a href="https://arxiv.org/abs/1906.11537" target="_blank" rel="noopener noreferrer">paper</a> on the lack of “in-between” uncertainty when using the mean-field approximation in Bayesian neural networks. Watch the <a href="https://www.facebook.com/icml.imls/videos/320132412242165/?t=1720" target="_blank" rel="noopener noreferrer">video</a> (beginning at 28:30), or view the <a href="../files/ICML_2019_Workshop_Presentation.pdf" target="_blank">slides</a>.
    </p>
  </div>
</div>

<div style="display:flex; align-items:flex-start; gap:0.8em; margin-bottom:2em;">
    <img src="/assets/images/talks/implicit.png"
     alt="Icon"
     width="50" height="50" style="width: 50px; height: 50px; object-fit: cover; border-radius: 6px; flex-shrink: 0; margin-top: 6px;">

  <div class="entry-body">
    <h3 style="margin-top: 0em; margin-bottom: 0.1em;">
      Implicit Variational Inference
    </h3>

    <span class="small-caps">
      cambridge machine learning reading group
    </span>

    <p style="margin-top: 0.6em;" class="text-justify">
      I gave a talk with <a href="https://davidrburt.github.io/" target="_blank" rel="noopener noreferrer">David Burt</a> introducing implicit variational inference, a way to obtain very flexible approximate posterior distributions for Bayesian inference. View the <a href="../files/Implicit_Inference_RG_notes.pdf" target="_blank">slides</a>.
    </p>
  </div>
</div>

<hr class="hr-ghost">

<a id="blog" class="anchor-offset"></a>
<h1>Blog Posts</h1>

<span style="font-style: italic;">Occasional writings and tutorials on machine learning.</span>

<a id="mlp-viz" class="anchor-offset"></a>
<div style="display:flex; align-items:flex-start; gap:0.8em; margin-bottom:2em; margin-top: 1.5em;">

  <img src="/assets/images/blogs/mlp-viz-icon.png"
       alt="MLP viz icon"
       width="50" height="50" style="width:50px; height:50px; object-fit:cover; border-radius:6px; flex-shrink:0; margin-top: 6px;">

  <div class="entry-body">
    <h3 style="margin-top: 0em;">
      <a href="/viz/mlp/" target="_blank" rel="noopener noreferrer">
        MLP Weight Evolution Visualizer
      </a>
    </h3>

    <p class="text-justify">
      This tool allows you to view the weights of a small three-layer <span class="small-caps">mlp</span> evolve as it trains on the <span class="small-caps">mnist</span> dataset. Created as an educational aid for an <span class="small-caps">ai</span> lecture course at the Mayo Clinic.
    </p>
  </div>
</div>

<a id="npf" class="anchor-offset"></a>
<div style="display:flex; align-items:flex-start; gap:0.8em; margin-bottom:2em;">

  <img src="/assets/images/blogs/npf-icon.png"
       alt="Neural Process Family icon"
       width="50" height="50" style="width:50px; height:50px; object-fit:cover; border-radius:6px; flex-shrink:0; margin-top: 6px;">

  <div class="entry-body">
    <h3 style="margin-top: 0em; margin-bottom: 1em;">
      <a id="neural-process-family" class="anchor-offset"></a>
      <a href="https://yanndubs.github.io/Neural-Process-Family/text/Intro.html" target="_blank" rel="noopener noreferrer">
        The Neural Process Family
      </a>
    </h3>

    <p style="margin-bottom:0; margin-top:-0.8em; font-size: 1.0rem">
      Yann Dubois, Jonathan Gordon, <span class="sans">Andrew Y.K. Foong</span>
    </p>

    <p style="margin-top:0.4em;" class="text-justify">
      Deep learning shines when there’s lots of data, but fails in low-data settings where uncertainty matters, commonly encountered in medical time-series. Neural processes are a family of models that tackles this by meta-learning a distribution over predictors, blending stochastic processes with neural networks. This site walks through the ideas, maths, and code from scratch.
    </p>
  </div>
</div>


<a id="pac-bayes-note" class="anchor-offset"></a>
<div style="display:flex; align-items:flex-start; gap:0.8em; margin-bottom:2em;">

  <img src="/assets/images/blogs/pac-bayes-note-icon.png"
       alt="PAC bayes icon"
       width="50" height="50" style="width:50px; height:50px; object-fit:cover; border-radius:6px; flex-shrink:0; margin-top: 6px;">

  <div class="entry-body">
    <h3 style="margin-top: 0em; margin-bottom: 1em;">
      <a href="/files/PAC_bayes_notes.pdf" target="_blank" rel="noopener noreferrer">
        A Philosophical Note on the Interpretation of Generalization Bounds in Machine Learning
      </a>
    </h3>

    <p style="margin-bottom:0; margin-top:-0.8em; font-size: 1.0rem">
      <span class="sans">Andrew Y.K. Foong</span>
    </p>

    <p style="margin-top:0.4em;" class="text-justify">
      This note explains a subtle limitation of a popular machine learning theory tool (<span class="small-caps">pac</span>-Bayes): while it can give useful guarantees about how well models might perform before seeing data, those guarantees become harder to interpret once the model has already been trained on a specific dataset.
      It argues that some common ways researchers justify these guarantees rely on “ignoring” information they actually have, which can make the conclusions less meaningful in practice, even if they are mathematically valid.
    </p>
  </div>
</div>


<a id="bayesian-awake" class="anchor-offset"></a>
<div style="display:flex; align-items:flex-start; gap:0.8em; margin-bottom:2em;">

  <img src="/assets/images/blogs/bayesian-icon.png"
       alt="Bayesian blog icon"
       width="50" height="50" style="width:50px; height:50px; object-fit:cover; border-radius:6px; flex-shrink:0; margin-top: 6px;">

  <div class="entry-body">
    <h3 style="margin-top: 0em; margin-bottom: 1em;">
      <a href="https://mlg.eng.cam.ac.uk/blog/2021/03/31/what-keeps-a-bayesian-awake-at-night-part-1.html" target="_blank" rel="noopener noreferrer">
        What Keeps a Bayesian Awake at Night?
      </a>
    </h3>

    <p style="margin-bottom:0; margin-top:-0.8em; font-size: 1.0rem">
      Wessel P. Bruinsma, <span class="sans">Andrew Y.K. Foong</span>, Richard E. Turner
    </p>

    <p style="margin-top:0.4em; margin-bottom:0;" class="text-justify">
      A two-part blog exploring the sunny arguments <span style="font-style: italic">for</span> Bayesian inference, and then, in part two, taking a critical perspective. Written by members of an avowedly Bayesian Cambridge research group, we look at where the theory breaks, the modelling compromises we make, and the computational hurdles that keep us up at night.
    </p>

    <p style="margin-top:0.5em;">
      <a href="https://mlg.eng.cam.ac.uk/blog/2021/03/31/what-keeps-a-bayesian-awake-at-night-part-1.html" target="_blank" rel="noopener noreferrer">
      <span class="small-caps">part 1: day</span>
      </a>
      &nbsp;&nbsp;<strong>|</strong>&nbsp;&nbsp;
      <a href="https://mlg.eng.cam.ac.uk/blog/2021/03/31/what-keeps-a-bayesian-awake-at-night-part-2.html" target="_blank" rel="noopener noreferrer">
      <span class="small-caps">part 2: night</span>
      </a>
    </p>
  </div>
</div>


<hr class="hr-ghost">

<a id="cv" class="anchor-offset"></a>
<h1>Curriculum Vitae</h1>

<p>
  My academic <span class="small-caps">cv</span> is available as a <span class="small-caps">pdf</span> 
  <a href="/files/CV.pdf" target="_blank" rel="noopener noreferrer">here</a>.
  <br>
  <span style="font-style: italic; color: #666; font-size: 1.0rem;">Last updated October 2026.</span><span class="tombstone" aria-hidden="true"></span>
</p>

