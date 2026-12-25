---
permalink: /
title: "Cheng Li’s Personal Website"
author_profile: true
redirect_from: 
- /about/
- /about.html
---

<style>
.home-justified {
  font-family: 'Times New Roman', Times, serif;
  line-height: 1.65;
  text-align: justify;
  text-justify: inter-ideograph;
  -webkit-hyphens: auto;
  -ms-hyphens: auto;
  hyphens: auto;
  overflow-wrap: break-word;
  word-wrap: break-word;
}

/* 标题保持左对齐，避免窄屏被强行拉散 */
.home-justified h1,
.home-justified h2,
.home-justified h3 {
  text-align: left;
  hyphens: none;
}

/* 解决手机端 code 标签不换行导致右边界错位或空隙过大的问题 */
.home-justified code {
  white-space: normal;
  word-break: break-word;
}

/* 列表两端对齐 */
.home-justified ol,
.home-justified ul {
  padding-right: 0;
}
.home-justified li {
  text-align: justify;
}

/* 统一表格占满 100% 宽度，使右边界与上下段落对齐 */
.home-justified table {
  display: table;
  width: 100%;
  table-layout: fixed;
  border-collapse: collapse;
  margin-left: 0;
  margin-right: 0;
}

/* 隐藏空的 Markdown 表头行 */
.home-justified thead {
  display: none;
}

.home-justified th:first-child,
.home-justified td:first-child {
  width: 140px;
  vertical-align: middle;
  text-align: center;
  padding: 10px 14px 10px 0;
}

.home-justified th:last-child,
.home-justified td:last-child {
  width: auto;
  vertical-align: middle;
  text-align: justify;
  padding: 10px 0;
}

.home-justified td:first-child img {
  width: 120px;
  max-width: 100%;
  height: auto;
  display: block;
  margin: 0 auto;
}

/* 手机端自适应：缩小左侧 Logo 列，给右侧文字留足空间 */
@media (max-width: 600px) {
  .home-justified td:first-child {
    width: 82px;
    padding: 8px 10px 8px 0;
  }
  .home-justified td:first-child img {
    width: 72px;
  }
  .home-justified td:last-child {
    padding: 8px 0;
  }
}
</style>

<div class="home-justified" lang="en" markdown="1">

Welcome to my homepage. I am currently an MPhil student at the Hong Kong University of Science and Technology (HKUST), supervised by <a href="https://scholar.google.com/citations?user=NUV28h8AAAAJ&hl=en"><code>Associate Prof. Dasa Gu</code></a> and co-supervised by <a href="https://scholar.google.com/citations?user=sB519ukAAAAJ&hl=en"><code>Chair Prof. Alexis Kai Hon Lau</code></a> (Head of ENVR, HKUST).  

I will be a PhD student at HKUST, majoring in IIP (AI, Data Science, and Remote Sensing) in Spring February 2027, supervised by <a href="https://scholar.google.com/citations?user=NUV28h8AAAAJ&hl=en"><code>Associate Prof. Dasa Gu</code></a> and <a href="https://scholar.google.com/citations?user=dcDrhzMAAAAJ&hl=zh-CN"><code>Chair Prof. Pan Hui</code></a> (IEEE Fellow, MAE, FREng, ACM Distinguished Scientist)（IEEE会士，欧洲科学院院士，英国皇家工程院外籍院士，ACM杰出科学家），co-supervised by <a href="https://english.ieecas.cn/sourcedb/zjrc/200906/t20090615_644492.html"><code>Prof. Zhisheng An</code></a>（Academician of the Chinese Academy of Science）（中国科学院院士）, <a href="https://ocac.zju.edu.cn/2020/0509/c50525a2094491/pagem.htm"><code>Prof. Delu Pan</code></a>（Academician of the Chinese Academy of Engineering）（中国工程院院士）and <a href="https://www.researchgate.net/profile/Chunjiang-Zhao"><code>Prof. Chunjiang Zhao</code></a>（Academician of the Chinese Academy of Engineering）（中国工程院院士）. I also work closely with <a href="https://soed.sio.org.cn/yjry/shuise-chenpeng.html"><code>Prof. Peng Chen</code></a>（中国国家优青）.

My research interests focus on AI for Environment, Remote Sensing, Computer Vision, Autonomous Driving and Machine Learning. I am also a research assistant at AIR, Tsinghua University advised by <a href="https://air.tsinghua.edu.cn/en/info/1046/1652.htm"><code>Assistant Prof. Zhao Hao</code></a>, and was an intern LLM autonomous driving algorithm engineer at Li Auto Inc. and Shanghai Innovation Institute, advised by <a href="https://scholar.google.com/citations?user=E1aaa_kAAAAJ&hl=zh-CN"><code>Dr. Zhihui Hao</code></a>, and <code>Mr. Gaoqiang Wu</code>. I was selected for the Asian Future Leader Scholarship Program (AFLSP) for 2024–2026 (100 students per year from top Asian universities).

## Education

|  |  |
|---|---|
| <img src="{{ '/images/MUST.png' | absolute_url }}" alt="MUST" width="120"> | **B.Sc. in Computer Science — Macau University of Science and Technology**<br>*2020 – 2024*<br><code>GPA 3.84/4.00</code> <code>President Medalist Award</code><br>Supervised by <a href="https://fie.must.edu.mo/id-1444/person/view/id-539.html"><code>Prof. Xiaolin Tian</code></a> |
| <img src="{{ '/images/HKUST.png' | absolute_url }}" alt="HKUST" width="120"> | **MPhil — The Hong Kong University of Science and Technology (HKUST)**<br>*2024 – 2026*<br><code>CGA 3.96/4.30</code> <code>Asian Future Leader Scholarship Program</code><br>Supervised by <a href="https://scholar.google.com/citations?user=NUV28h8AAAAJ&hl=en"><code>Associate Prof. Dasa Gu</code></a> and <a href="https://scholar.google.com/citations?user=sB519ukAAAAJ&hl=en"><code>Chair Prof. Alexis Kai Hon Lau</code></a> |
| <img src="{{ '/images/HKUST.png' | absolute_url }}" alt="HKUST" width="120"> | **PhD student— The Hong Kong University of Science and Technology (HKUST)**<br>*From Spring 2027*<br><code>Program: IIP (AI, Data Science & Remote Sensing)</code><br>Supervised by <a href="https://scholar.google.com/citations?user=NUV28h8AAAAJ&hl=en"><code>Associate Prof. Dasa Gu</code></a> and <a href="https://scholar.google.com/citations?user=dcDrhzMAAAAJ&hl=zh-CN"><code>Chair Prof. Pan Hui</code></a><br>Co-supervised by <a href="https://www.ieecas.cn/sourcedb/zw/team/202108/t20210817_6157771.html"><code>Prof. Zhisheng An</code></a>, <a href="https://baike.baidu.com/item/赵春江/1476430?bst=1798043222.d1852a032527c150"><code>Prof. Chunjiang Zhao</code></a> and <a href="https://ocac.zju.edu.cn/2020/0509/c50525a2094491/pagem.htm"><code>Prof. Delu Pan</code></a> |

## Work Experiences

|  |  |
|---|---|
| <img src="{{ '/images/LiAuto.png' | absolute_url }}" alt="Li Auto" width="120"> | **Intern LLM Autonomous Driving Algorithm Engineer — Li Auto & Shanghai Innovation Institute**<br>*Nov. 2025 – Mar 2026*<br>Advised by <a href="https://air.tsinghua.edu.cn/en/info/1046/1652.htm"><code>Assistant Prof. Zhao Hao</code></a>, <a href="https://scholar.google.com/citations?user=E1aaa_kAAAAJ&hl=zh-CN"><code>Dr. Zhihui Hao</code></a> and <code>Mr. Gaoqiang Wu</code> |
| <img src="{{ '/images/Lightwheel.png' | absolute_url }}" alt="Lightwheel AI Inc." width="120"> | **Intern Engineer — Lightwheel AI Inc.**<br>*Mar. 2025 – present*<br>Advised by <a href="https://air.tsinghua.edu.cn/en/info/1046/1652.htm"><code>Assistant Prof. Zhao Hao</code></a> |
| <img src="{{ '/images/SHAILab.png' | absolute_url }}" alt="Shanghai AI Lab" width="120"> | **Research Intern — Shanghai AI Lab**<br>*Dec. 2025 – present*<br>Advised by <a href="https://scholar.google.com/citations?user=BEDNoZIAAAAJ&hl=en"><code>Dr. Hao Chen</code></a> |
| <img src="{{ '/images/TsinghuaAIR.jfif' | absolute_url }}" alt="AIR Tsinghua University" width="120"> | **Research Assistant — AIR, Tsinghua University**<br>*Jan. 2024 – present*<br>Advised by <a href="https://air.tsinghua.edu.cn/en/info/1046/1652.htm"><code>Assistant Prof. Zhao Hao</code></a> |
| <img src="{{ '/images/QAX.jpg' | absolute_url }}" alt="QiAnXin (Macau) Inc." width="120"> | **Intern Network Security Engineer — QiAnXin (Macau) Inc.**<br>*Jul. 2023 – Aug. 2023* |
| <img src="{{ '/images/HKU.png' | absolute_url }}" alt="HKU LSR" width="120"> | **Research Assistant — Lab for Space Research, The University of Hong Kong (HKU)**<br>*Jul. 2023* |
| <img src="{{ '/images/CAS.png' | absolute_url }}" alt="AIR, Chinese Academy of Sciences" width="120"> | **Research Assistant — AIR, Chinese Academy of Sciences**<br>*May 2023 – Jul. 2023*<br>Advised by <a href="https://people.ucas.ac.cn/~shenzhanfeng"><code>Prof. Zhanfeng Shen</code></a> |
| <img src="{{ '/images/PKU.png' | absolute_url }}" alt="Peking University" width="120"> | **Research Intern — Peking University**<br>*Jul. 2022 – Aug. 2022*<br>Advised by <a href="https://irsgis.pku.edu.cn/ls/dh1111/cxw/index.htm"><code>Prof. Xiuwan Chen</code></a> |

Awards & Prizes
======
1. the Outstanding Student Paper (Best student paper) of 2026 Chinese Conference on Pattern Recognition and Computer Vision (first author)
2. the Best student paper competition finalist of 2026 IEEE IGARSS (corresponding author)
3. the 2024-2026 Asian Future Leader Scholarship (AFLSP) Awardee.  
4. the 2024 Presidents Medalist Awardee of MUST.  
5. Awarded the 2020 - 2021, 2021-2022, 2022-2023 Dean' s Honour List in the School of Computer Science and Engineering, MUST.  
6. Awarded First Prize of the 2024 (19th) Cross-Strait and Hong Kong-Macao College Student Computer Innovation Competition Finals. (Including China Mainland, Taiwan, Hong Kong and Macao)  
7. Awarded First Prize of the 2024 Zhuhai-Macau Computer Design Competition (Big Data and Artificial Intelligence Technology Application Track).  
8. Awarded the Bank of China Scholarship for 2021 - 2022.  
9. Awarded the Dean' s Scholarship for 2021 - 2022 in the School of Computer Science and Engineering, MUST  
10. Awarded 2023-2024 Academic Excellent Award in the MUST  
11. Awarded the Grand (First) Prize in the annual finals of the 5th "Bei Dou Star" Innovation and Innovation Competition (Silk Road International Challenge) organized by China Satellite Navigation Association.
12. Awarded 2025 Dream Builder HKUST Entrepreneurship Center Funding.

Services:
------
Reviewer of: 2025 IROS (top conference in Robotics); IEEE Robotics and Automation Letters (top journal in Robotics); Signal, Image and Video Processing (JCR Q3)

</div>
