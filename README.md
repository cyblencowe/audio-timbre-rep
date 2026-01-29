# audio-timbre-rep
### Overview
This project explores how timbre can be represented computationally using commonly used audio features, and how different sounds relate to one another in feature space.
Rather than aiming to optimise classification performance, the focus is on understanding how acoustic features capture perceptual qualities of sound, and how these representations can be visualised and interpreted.
The project sits at the intersection of audio signal processing, machine learning, and auditory perception.

### Motivation
Timbre is a defining characteristic of sound, allowing us to distinguish between sources that share the same pitch and loudness. Despite its importance in music and auditory perception, timbre is not directly observable and must be inferred from complex acoustic cues.
This project aims to investigate:
Which commonly used audio features capture aspects of timbre
How different sound sources cluster in feature space
How dimensionality reduction and visualisation can support interpretation of these representations

### Methods
The project uses a combination of classical audio signal processing and unsupervised learning techniques.
Features are extracted from short audio segments, including:
Spectral centroid
Spectral bandwidth
Spectral flatness
Root-mean-square (RMS) energy

### Representation & analysis
- Acoustic features are standardised prior to analysis
- Pairwise distances between sounds are computed in feature space
- Multidimensional scaling (MDS) is used to obtain low-dimensional embeddings that preserve dissimilarity structure
- Unsupervised clustering is performed using k-means and density-based methods
- Embeddings are visualised in 2D and 3D to explore relationships between sound sources

### Data
Audio data is drawn from publicly available sound datasets and online sound libraries.
To keep the repository lightweight, raw audio files are not included; instructions for obtaining the data are provided in the data/ directory.

### Results & visualisation
The project produces:

Low-dimensional visualisations of timbre representations

Cluster plots highlighting similarities between sound sources

Comparative analyses of different feature sets

These visualisations are used as exploratory tools rather than definitive perceptual models.

### LO
Audio feature extraction using Python

Exploratory data analysis in high-dimensional spaces

Working with perceptual data

Interpreting model outputs in relation to auditory perception

### Limitations
Feature sets are hand-designed and may not capture all perceptually relevant cues

Clustering does not imply perceptual equivalence

No behavioural or perceptual validation is included

### Extensions
Comparing classical features with learned representations

Incorporating temporal dynamics

Linking computational representations to perceptual or neuroscientific data

### Tech stack 
Python

librosa

NumPy

scikit-learn

matplotlib / seaborn

Plotly (for interactive visualisation)

### Status
This project is under active development and intended as a learning and exploration tool.
