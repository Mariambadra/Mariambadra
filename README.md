<div align="center">

# Mariam Badr
### Bioinformatics & ML Researcher

*Epigenetics · Deep Learning · NGS · Genomic Variant Analysis*

[![LinkedIn](https://img.shields.io/badge/LinkedIn-mariam--badr2-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://linkedin.com/in/mariam-badr2)
[![Email](https://img.shields.io/badge/Email-mariam.badr@outlook.com-D14836?style=flat&logo=gmail&logoColor=white)](mailto:mariam.badr@outlook.com)
[![Kaggle](https://img.shields.io/badge/Kaggle-mariamali12-20BEFF?style=flat&logo=kaggle&logoColor=white)](https://kaggle.com/mariamali12)
[![Location](https://img.shields.io/badge/📍-Giza,_Egypt-gray?style=flat)](#)

</div>

---

I work at the intersection of epigenomics and machine learning — building models that make sense of histone modifications, gene regulation, and genomic variation. My background spans wet-lab biotechnology and computational research, which means I think about biology when I write code and think about code when I design experiments.

My MSc thesis focused on H3K27me3 in breast cancer. Since then I've moved into deep learning for regulatory genomics, with a specific interest in how chromatin state predicts gene expression. I'm currently building toward a PhD in AI/bioinformatics.

---

## Featured projects

### 🧬 deepchrome
**CNN + BiLSTM + Attention for gene expression prediction from histone marks**

Predicts gene expression levels using histone modification signals (H3K4me3, H3K27me3, H3K36me3, and others) from ENCODE data. The architecture combines a convolutional layer for local feature extraction, a bidirectional LSTM for sequence context, and an attention mechanism to weight the most informative genomic regions.

- **AUROC: 0.92** on the E047 cell line
- Trained on 56 cell types from the DeepChrome benchmark dataset
- Outperforms baseline CNN and LSTM-only approaches

> `Python` · `PyTorch` · `BiLSTM` · `Attention` · `Epigenomics` · `ENCODE`

---

### 🔬 ChromTransformer
**Transformer-based model for histone mark → gene expression prediction**

A follow-up to deepchrome that replaces the recurrent layers with a Transformer encoder. Explores whether self-attention alone can capture the long-range chromatin dependencies that BiLSTM handles sequentially.

- Direct comparison with deepchrome on the same benchmark
- Investigates positional encoding strategies for fixed-length genomic windows
- Part of an ongoing line of work on attention mechanisms for regulatory genomics

> `Python` · `PyTorch` · `Transformer` · `Self-Attention` · `Genomics`

---

### 🦠 Genetic_variation_CoV-2
**MSA and conservation analysis of SARS-CoV-2 genes from Egyptian patient samples**

Multiple sequence alignment and conservation scoring across key SARS-CoV-2 genes (Spike, ORF1ab, N protein) using sequences collected from Egyptian COVID-19 patients. Identifies mutation hotspots relative to the Wuhan reference genome and tracks variant-specific substitutions.

- Egyptian patient cohort — locally relevant epidemiological context
- Conservation scoring with Shannon entropy across aligned positions
- Phylogenetic analysis to place Egyptian sequences in the global variant landscape

> `Python` · `Biopython` · `MSA` · `Phylogenetics` · `SARS-CoV-2` · `Genomic Epidemiology`

---

## Skills

**Languages**
`Python` `R` `SQL` `Bash`

**ML / Deep Learning**
`PyTorch` `TensorFlow` `Scikit-learn` · Random Forest · XGBoost · Logistic Regression · CNNs · LSTMs · Transformers

**Bioinformatics**
`NGS analysis` `GATK` `BWA` `STAR` `DESeq2` `Biopython` · Variant calling · ChIP-seq · RNA-seq · Multiple sequence alignment

**Tools & platforms**
`Git` `Linux` `Jupyter` `Google Colab` · ENCODE · UCSC Genome Browser

---

## Education & certifications

| | |
|---|---|
| MSc, Medical Biotechnology | Misr University · GPA 3.82/4.0 |
| Diploma, Basic Bioinformatics | Ain Shams University · GPA 4.0/4.0 |
| BSc, Biotechnology | Misr University · 2nd in class |
| ML Specialization | DeepLearning.AI / Stanford |
| AI/ML in Precision Medicine | Stanford Medicine |
| AI Engineer | Coursera |

**Publication:** Badr M. et al. (2016). Procaine-induced epigenetic changes in HCT116 colon cancer cells. *BioMed Research International.*

---

## GitHub stats

<div align="center">

![Mariam's GitHub Stats](https://github-readme-stats.vercel.app/api?username=Mariambadra&show_icons=true&hide_border=true&count_private=true&theme=default)

![Top Languages](https://github-readme-stats.vercel.app/api/top-langs/?username=Mariambadra&layout=compact&hide_border=true&theme=default)

</div>

---

<div align="center">
<sub>Open to PhD collaborations and research opportunities in AI-driven genomics.</sub>
</div>
