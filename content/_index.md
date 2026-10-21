---
# Leave the homepage title empty to use the site title
title: ''
summary: ''
date: 2022-10-24
type: landing

design:
  # Default section spacing
  spacing: '6rem'

sections:
  - block: resume-biography-3
    content:
      # Choose a user profile to display (a folder name within `content/authors/`)
      username: me
      # Homepage bio, rendered as Markdown (blank line = new paragraph).
      # Overrides the plain-text `bio` in data/authors/me.yaml, which is still
      # used for the author card on blog posts.
      text: |-
        I am an AI researcher working on multimodal learning, synthetic media analysis,
        and human-centred decision support. I am a Post-doctoral Research Fellow at the
        Augmented Human Lab (AHLab), National University of Singapore (NUS), where I build
        context-aware multimodal Small Language Model (SLM) interfaces and explainable
        Human-AI Interaction systems for real-time decision support in high-risk
        scenarios. I also serve part-time as a Founding Engineer at NexZ, building an
        enterprise AI engine for workflow automation.

        Previously I spent two years at TikTok (ByteDance) as a Machine Learning Engineer in
        Content Intelligence, shipping large-scale video deduplication and real-time
        moderation systems for TikTok LIVE. I hold a PhD in Computer Science from NUS
        (2024), with a thesis on digital face synthesis and deepfake analysis.
      # Show a call-to-action button under your biography? (optional)
      button:
        text: Download Resume
        url: uploads/Resume_Sanjay_Saha.pdf
      headings:
        about: "Hi! I'm Sanjay ..."
        education: 
        interests: Research Interests
    design:
      # Use the new Gradient Mesh which automatically adapts to the selected theme colors
      background:
        gradient_mesh:
          enable: true

      # Name heading sizing to accommodate long or short names
      name:
        size: md # Options: xs, sm, md, lg (default), xl

      # Avatar customization
      avatar:
        size: medium # Options: small (150px), medium (200px, default), large (320px), xl (400px), xxl (500px)
        shape: circle # Options: circle (default), square, rounded
  - block: markdown
    content:
      title: '📰 Recent News'
      subtitle: ''
      # HOW TO UPDATE: add the newest item at the TOP of the first <ul> (visible list),
      # in the same `<li><strong>Month Year</strong> — text</li>` format. This block is
      # raw HTML (needed for the collapsible <details>), so Markdown syntax is NOT
      # processed inside it — use real tags: <em>...</em>, <strong>...</strong>,
      # <a href="https://url">text</a>. Keep the visible list to ~7-8 items — when it
      # grows past that, move the oldest visible item down into the <ul> inside
      # <details> (the collapsed "earlier news" list) rather than deleting it.
      text: |-
        <ul>
        <li><strong>Oct 2026</strong> — Served as a reviewer for the BMVC 2026 GlobalSouthCV workshop.</li>
        <li><strong>Sept 2026</strong> — Invited talk, <em>Multimodal AI</em>, at Brac University.</li>
        <li><strong>Sept 2026</strong> — Served as a reviewer for the NeurIPS 2026 GlobalSouthAI workshop.</li>
        <li><strong>Aug 2026</strong> — Paper accepted at the ACM MM 2026 IMPACT workshop.</li>
        <li><strong>Aug 2026</strong> — Served as a reviewer for the ACM MM 2026 IMPACT workshop.</li>
        <li><strong>Jul 2026</strong> — Invited talk, <em>Multimodal Video and Image Understanding</em>, at Curtin University, Australia.</li>
        <li><strong>Jun 2026</strong> — Invited talk, <em>Facial Deepfake Detection in the Open-Set Paradigm</em>, at the CVPR 2026 PPMisDet workshop.</li>
        <li><strong>May 2026</strong> — Joined the <a href="https://ahlab.org/">Augmented Human Lab</a> at NUS as a Post-doctoral Research Fellow, after two years at TikTok.</li>
        </ul>
        <details class="mt-2">
        <summary class="cursor-pointer select-none text-primary-600 dark:text-primary-400 hover:underline">Show earlier news</summary>
        <ul class="mt-2">
        <li><strong>2026</strong> — Two papers accepted at <strong>ACM SIGKDD 2026</strong> — one in the main proceedings on dynamic content moderation in livestreams, one in the Applied Data Science track on large-scale video deduplication.</li>
        <li><strong>2026</strong> — <em>Nostalgic appeal in prosocial deepfakes of deceased and living artists</em> accepted at <strong>Behaviour &amp; Information Technology</strong>.</li>
        <li><strong>2026</strong> — <em>Resurrecting historical figures: The persuasive power of deepfakes versus text-based first-person narratives</em> accepted at <strong>Mass Communication and Society</strong>.</li>
        <li><strong>2026</strong> — <em>Beyond deepfake vs real: Facial deepfake detection in the open-set paradigm</em> published at the <strong>CVPR 2026</strong> workshops.</li>
        <li><strong>Nov 2025</strong> — Joined <strong>NexZ</strong> as a part-time Founding Engineer, building an enterprise AI engine for workflow automation.</li>
        </ul>
        </details>
    design:
      columns: '1'
  - block: markdown
    content:
      title: '📚 My Research'
      subtitle: ''
      text: |-
        My research explores the intersection of computer vision, multimodal content understanding and biometric security. During my PhD at the National University of Singapore, I developed algorithms to assess AI-generated content (AIGC) while also conducting interdisciplinary studies on how manipulated media impacts audience perception and digital literacy. 
        
        My academic works published in top-tier venues like ICCV, KDD, and Pattern Recognition, are deeply driven by practical, real-life AI/ML challenges. At TikTok, I translated these foundational research ideas into production-scale multimodal AI systems, designing robust computer vision and retrieval pipelines to safeguard high-volume livestreaming environments. I now build multimodal small language model interfaces and explainable human-robot interaction systems at the Augmented Human Lab, NUS.

        Feel free reach out to collaborate 😃
    design:
      columns: '1'
  - block: markdown
    content:
      title: '🧑‍🎓 My Teaching'
      subtitle: ''
      text: |-
        I've spent over eight years teaching across multiple universities, and I'm deeply passionate about making complex technical subjects accessible and engaging. My teaching journey has taken me through roles as an Assistant Professor, Lecturer at UIU and UAP (Dhaka), and Graduate Teaching Assistant at the National University of Singapore (NUS). 
        
        Along the way, I've taught a wide variety of classes, everything from foundational algorithms and programming to advanced applied machine learning. I really enjoy breaking down advanced AI concepts for inter-disciplinary cohorts, making sure students from all backgrounds feel confident tackling the material. I also place a heavy emphasis on personalized mentorship, and one of my favorite experiences has been guiding undergraduate research groups through to their first peer-reviewed publications. 
    design:
      columns: '1'
---
