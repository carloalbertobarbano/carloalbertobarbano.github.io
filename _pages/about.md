---
description: "Carlo Alberto Barbano, Starting Researcher in the MIND team at Inria Saclay, working on foundation models for fMRI and brain–behaviour prediction."
permalink: /
title: "Carlo Alberto Barbano"
layout: home
redirect_from: [/about/, /about.html]
---

<header class="home-hero">
  <div class="wrap">
    <img class="hero-photo" src="/images/profile-hero.jpg" alt="Carlo Alberto Barbano">
    <div class="hero-text">
      <h1>Carlo Alberto Barbano</h1>
      <p class="lede">I am a Starting Researcher in the <a href="https://team.inria.fr/mind/">MIND</a> team at Inria Saclay, working on foundation models for fMRI and brain–behaviour prediction.</p>
      <nav class="home-links">
        <a href="mailto:carlo.barbano@inria.fr">Contact</a>
        <a href="{{ site.author.googlescholar }}">Google Scholar</a>
        <a href="https://github.com/{{ site.author.github }}">GitHub</a>
        <a href="{{ site.author.orcid }}">ORCID</a>
      </nav>
    </div>
  </div>
</header>

<section class="home-research">
  <div class="wrap" markdown="0">
    <h2>Research</h2>

    <article class="project project--featured project--media project--media-left">
      <img class="project-media" src="/images/research/brainpfn-card.svg" alt="BrainPFN: from fMRI to connectivity, sampled brain–behaviour mechanisms, meta-training, and prediction on new data">
      <div class="project-body">
        <div class="project-head">
          <h3><a href="/research/#fmri">Foundation models for fMRI</a></h3>
        </div>
        <p>BrainPFN, a transformer meta-trained on synthetic tasks built from real functional connectivity (FC) matrices, predicts behavioural scores for a new cohort in a single forward pass, without refitting. It is most useful in small-sample studies, the common case in fMRI. Related work covers pretraining targets derived from FC and self-supervised learning from raw fMRI time series.</p>
        <p class="project-links"><a href="https://github.com/carloalbertobarbano/BrainPFN">Code &amp; Weights</a><a href="https://arxiv.org/abs/2611.06934">Paper</a><a href="/research/brainpfn/">See more</a></p>
      </div>
    </article>

    <article class="project project--split">
      <div class="project-body">
        <div class="project-head">
          <h3><a href="/research/#open-fmind">Open-fMIND</a></h3>
        </div>
        <p>An open fMRI collection built from public OpenNeuro studies, uniformly preprocessed and released as parcellated timeseries and FC matrices for several atlases.</p>
        <p class="project-links"><a href="/openfmind/">Project page</a><a href="https://arxiv.org/abs/2611.21215">Read the paper</a><a href="https://huggingface.co/datasets/cbarbano/open-fmind">Download the data</a></p>
      </div>
      <ul class="project-stats">
        <li><strong>11,379</strong> subjects</li>
        <li><strong>45,731</strong> functional runs</li>
        <li><strong>52</strong> atlases</li>
      </ul>
    </article>

    <article class="project project--media">
      <div class="project-body">
        <div class="project-head">
          <h3><a href="/research/#brain-anatomy">Foundation and normative models of brain anatomy</a></h3>
        </div>
        <p>AnatCL, a foundation model for anatomical brain MRI, normative models for anomaly detection, and models of brain and disease development.</p>
        <p class="project-links"><a href="https://github.com/EIDOSLAB/AnatCL">Code &amp; Weights</a><a href="https://www.sciencedirect.com/science/article/pii/S0167865525003848">Paper</a><a href="/research/anatcl/">See more</a></p>
      </div>
      <img class="project-media" src="/images/research/anatcl-card.svg" alt="AnatCL: anatomical MRI, morphological descriptors and contrastive pre-training">
    </article>

    <p class="home-more"><a href="/research/earlier-work/">Earlier work</a> covered contrastive learning and debiasing. If you are interested in collaborating, <a href="mailto:carlo.barbano@inria.fr">contact me</a>.</p>
  </div>
</section>

<section class="home-resources">
  <div class="wrap" markdown="0">
    <div class="resources-box">
      <h2>Open source software</h2>
      <ul>
        <li><a href="https://github.com/carloalbertobarbano/BrainPFN">BrainPFN</a>
          <span>Pretrained BrainPFN model for predicting behavioural scores from resting-state FC, with a scikit-learn interface. <code>pip install brainpfn</code></span></li>
        <li><a href="https://github.com/EIDOSLAB/AnatCL">AnatCL</a>
          <span>Code and pre-trained weights for the AnatCL brain MRI models. <code>pip install anatcl</code></span></li>
        <li><a href="https://github.com/EIDOSLAB/simplify">Simplify</a>
          <span>Removes the zeroed-out parts of a pruned PyTorch model, so that it actually runs faster. <code>pip install torch-simplify</code></span></li>
        <li><a href="https://github.com/EIDOSLAB/torchstain">torchstain</a>
          <span>Stain normalization and augmentation for histopathology images, on GPU, with PyTorch, TensorFlow and NumPy backends. I maintain it. <code>pip install torchstain</code></span></li>
        <li><a href="https://github.com/carloalbertobarbano/cardkit">cardkit</a>
          <span>Animated figures with matplotlib: a scene written once in Python, exported as GIF, WebP, MP4 and animated SVG. It powers the animations on this website. <code>pip install cardkit-anim</code> <a href="/cardkit/">Learn More &rarr;</a></span></li>
      </ul>
    </div>
  </div>
</section>

<section class="home-updates">
  <div class="wrap home-cols" markdown="0">
    <div class="home-side">
      <div class="home-news">
      <h2>News</h2>
      <ul>
        <li><span class="date">Dec. 2026</span><span>Two papers accepted at <strong>ICLR 2027</strong>: <a href="https://arxiv.org/abs/2611.06934">BrainPFN</a> and <a href="https://arxiv.org/abs/2609.37642">Flattening the Connectome Spectrum</a>.</span></li>
        <li><span class="date">Nov. 2026</span><span><a href="/openfmind/">Open-fMIND</a> is released: parcellated fMRI timeseries and FC matrices from 322 OpenNeuro datasets (11,379 subjects, 52 atlases). <a href="https://arxiv.org/abs/2611.21215">Paper</a> · <a href="https://huggingface.co/datasets/cbarbano/open-fmind">Data</a>.</span></li>
        <li><span class="date">Sep. 2026</span><span><a href="https://arxiv.org/abs/2611.06934">BrainPFN</a> preprint is out.</span></li>
        <li><span class="date">May 2026</span><span><a href="https://hal.science/hal-05632181">TIMBER</a> preprint, on self-supervised representation learning from raw fMRI time series, is out.</span></li>
        <li><span class="date">Nov. 2025</span><span>I am now a <strong>Starting Researcher</strong> at <a href="https://team.inria.fr/mind/">Inria Saclay, MIND team</a>.</span></li>
        <li><span class="date">Jan. 2025</span><span>Visiting Researcher at <a href="https://team.inria.fr/mind/">Inria MIND</a>, studying the link between functional connectivity and cognition with contrastive learning.</span></li>
        <li><span class="date">Dec. 2024</span><span>Became a member of the <a href="https://ellis.eu/">ELLIS Society</a>.</span></li>
        <li><span class="date">Mar. 2024</span><span>Member of the newborn <a href="https://www.aslto3.piemonte.it/azienda/progetti/progetti-aziendali/aslto3-radiomics-lab/">ASL TO3 Radiomics Lab</a> in Rivoli, Italy.</span></li>
      </ul>
      </div>
      <div class="home-timeline">
        <h2>Positions</h2>
        <ul>
          <li><span class="when">Nov. 2025 – now</span><strong>Starting Researcher</strong>, <a href="https://team.inria.fr/mind/">Inria Saclay, MIND</a></li>
          <li><span class="when">Jan. – Feb. 2025</span><strong>Visiting Researcher</strong>, <a href="https://team.inria.fr/mind/">Inria MIND</a></li>
          <li><span class="when">Dec. 2023 – Oct. 2025</span><strong>Postdoctoral Researcher</strong>, deep learning for medical imaging, <a href="https://www.unito.it">University of Turin</a></li>
        </ul>
      </div>
      <div class="home-timeline">
        <h2>Education</h2>
        <ul>
          <li><span class="when">2020 – 2023</span><strong>Ph.D. in Computer Science</strong>, <a href="https://www.telecom-paris.fr/en/home">Télécom Paris</a> and <a href="https://www.unito.it">University of Turin</a> (cotutelle). Thesis: <em>Collateral-Free Learning of Deep Representations: From Natural Images to Biomedical Applications</em></li>
          <li><span class="when">2018 – 2020</span><strong>M.Sc. in Artificial Intelligence</strong>, University of Turin</li>
        </ul>
      </div>
      <div class="home-timeline">
        <h2>Supervision</h2>
        <ul>
          <li><span class="when">Feb. 2026 – now</span><strong>Akshita Kumar</strong>, Ph.D. student, Institut Polytechnique de Paris, co-supervised with Pietro Gori. Self-supervised learning for longitudinal and multimodal brain imaging · <a href="https://theses.fr/s428919">Thesis</a></li>
        </ul>
      </div>
    </div>
    <div class="home-pubs">
    <h2>Selected publications</h2>
    <ul>
      <li>
        <a class="thumb" href="https://arxiv.org/abs/2611.06934" tabindex="-1" aria-hidden="true"><img src="/images/pubs/brainpfn.png" alt="" loading="lazy" width="88" height="88"></a>
        <div>
          <span class="title"><a href="https://arxiv.org/abs/2611.06934">BrainPFN: Amortized Brain-Behaviour Prediction via Prior-Data Fitted Networks</a></span>
          <span class="meta"><u>C. A. Barbano</u>, D. Wassermann</span>
          <span class="meta"><span class="venue">ICLR</span>, 2027</span>
        </div>
      </li>
      <li>
        <a class="thumb" href="https://www.sciencedirect.com/science/article/pii/S0167865525003848" tabindex="-1" aria-hidden="true"><img src="/images/pubs/anatcl.png" alt="" loading="lazy" width="88" height="88"></a>
        <div>
          <span class="title"><a href="https://www.sciencedirect.com/science/article/pii/S0167865525003848">Anatomical foundation models for brain MRIs</a></span>
          <span class="meta"><u>C. A. Barbano</u>, M. Brunello, B. Dufumier&nbsp;et&nbsp;al.</span>
          <span class="meta"><span class="venue">Pattern Recognition Letters</span>, 2026</span>
        </div>
      </li>
      <li>
        <a class="thumb" href="https://doi.org/10.1016/j.patrec.2026.02.032" tabindex="-1" aria-hidden="true"><img src="/images/pubs/brain-age-robust.png" alt="" loading="lazy" width="88" height="88"></a>
        <div>
          <span class="title"><a href="https://doi.org/10.1016/j.patrec.2026.02.032">Robust brain age estimation from structural MRI with contrastive learning</a></span>
          <span class="meta"><u>C. A. Barbano</u>, B. Dufumier, E. Duchesnay&nbsp;et&nbsp;al.</span>
          <span class="meta"><span class="venue">Pattern Recognition Letters</span>, 2026</span>
        </div>
      </li>
      <li>
        <a class="thumb" href="https://arxiv.org/abs/2211.08326" tabindex="-1" aria-hidden="true"><img src="/images/pubs/brain-age-isbi.png" alt="" loading="lazy" width="88" height="88"></a>
        <div>
          <span class="title"><a href="https://arxiv.org/abs/2211.08326">Contrastive learning for regression in multi-site brain age prediction</a><span class="badge">Best poster</span></span>
          <span class="meta"><u>C. A. Barbano</u>, B. Dufumier, E. Duchesnay&nbsp;et&nbsp;al.</span>
          <span class="meta"><span class="venue">ISBI</span>, 2023</span>
        </div>
      </li>
      <li>
        <a class="thumb" href="https://arxiv.org/abs/2211.05568" tabindex="-1" aria-hidden="true"><img src="/images/pubs/unbiased-supcon.png" alt="" loading="lazy" width="88" height="88"></a>
        <div>
          <span class="title"><a href="https://arxiv.org/abs/2211.05568">Unbiased Supervised Contrastive Learning</a></span>
          <span class="meta"><u>C. A. Barbano</u>, B. Dufumier, E. Tartaglione&nbsp;et&nbsp;al.</span>
          <span class="meta"><span class="venue">ICLR</span>, 2023</span>
        </div>
      </li>
      <li>
        <a class="thumb" href="https://arxiv.org/abs/2206.01646" tabindex="-1" aria-hidden="true"><img src="/images/pubs/kernel-cl.png" alt="" loading="lazy" width="88" height="88"></a>
        <div>
          <span class="title"><a href="https://arxiv.org/abs/2206.01646">Integrating Prior Knowledge in Contrastive Learning with Kernel</a></span>
          <span class="meta">B. Dufumier, <u>C. A. Barbano</u>, R. Louiset&nbsp;et&nbsp;al.</span>
          <span class="meta"><span class="venue">ICML</span>, 2023</span>
        </div>
      </li>
      <li>
        <a class="thumb" href="https://arxiv.org/abs/2103.02023" tabindex="-1" aria-hidden="true"><img src="/images/pubs/end.png" alt="" loading="lazy" width="88" height="88"></a>
        <div>
          <span class="title"><a href="https://arxiv.org/abs/2103.02023">EnD: Entangling and Disentangling deep representations for bias correction</a></span>
          <span class="meta">E. Tartaglione, <u>C. A. Barbano</u>, M. Grangetto</span>
          <span class="meta"><span class="venue">CVPR</span>, 2021</span>
        </div>
      </li>
    </ul>
    <p class="home-more"><a href="{{ site.author.googlescholar }}">All publications on Google Scholar →</a></p>
    </div>
  </div>
</section>
