---
# Leave the homepage title empty to use the site title
title: ''
date: 2025-09-12
type: landing

design:
  # Default section spacing
  spacing: '6rem'

sections:
  - block: resume-biography-3
    content:
      # Choose a user profile to display (a folder name within `content/authors/`)
      username: admin
      text: ''
      # Show a call-to-action button under your biography? (optional)
      button:
        text: Download CV
        url: uploads/resume.pdf
      headings:
        about: 个人简介
        education: 教育经历
        interests: 科研兴趣
  - block: markdown
    content:
      title: '📚 科研内容'
      subtitle: ''
      text: |-
        课题组结合单分子磁镊、单分子荧光成像和冷冻电镜结构分析，研究 RNA 聚合酶与核酸、调控蛋白及小分子的相互作用，解析基因转录的动态调控机制。

        **转录起始与终止的动态调控**

        我们以细菌转录因子 Rob 为例，研究转录因子如何影响 RNA 聚合酶识别启动子和打开 DNA 双链的过程。在真核转录终止研究中，我们关注解旋酶 Sen1 如何促进 RNA 聚合酶 II 从 DNA 上解离，并探索与 4 型肌萎缩侧索硬化症（ALS4）相关的突变如何影响人类同源蛋白 Senataxin（SETX）的功能。

        **R-loop 的形成、解离与炎症基因表达**

        新生 RNA 与 DNA 模板链重新配对，可形成称为 R-loop 的三链结构。我们测量 R-loop 的形成频率和存续时间，结合细胞成像与基因表达分析，研究炎症刺激下 R-loop 的分布变化及其对炎症相关基因转录的影响。

        **中药活性成分筛选与作用机制**

        我们在体外重建转录体系，分析中药来源的小分子对启动子识别、DNA 局部解链和转录暂停的影响，并结合细胞实验，研究这些分子如何调节炎症或氧化应激条件下的基因表达。

        [查看详细研究方向](/research/)
    design:
      columns: 1
  - block: collection
    id: papers
    content:
      title: '发表论文'
      text: ''
      filters:
        folders:
          - publication
        exclude_featured: false
    design:
      view: citation
  - block: collection
    id: projects
    content:
      title: '科研项目'
      filters:
        folders:
          - project
        featured_only: false
    design:
      view: article-grid
    columns: 2
  - block: collection
    id: news
    content:
      title: '新闻动态'
      filters:
        folders:
          - news
    design:
      # Choose a layout view
      view: card
      columns: 1
  - block: collection
    id: contact
    content:
      title: '招生招聘'
      filters:
        folders:
          - contact
    # design:
     # view: 🗃️card
      # columns: 1
  
---
