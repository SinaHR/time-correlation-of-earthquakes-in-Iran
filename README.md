[README.md](https://github.com/user-attachments/files/36179311/README.md)
# Earthquake Network of Iranian Plateau

**Sina Hamedani Raja** — May 18, 2018

## Contents

1. [Introduction](#1-introduction)
2. [Constructing the earthquake network](#2-constructing-the-earthquake-network)
   - 2.1 [Data](#21-data)
   - 2.2 [Method](#22-method)
3. [Results](#3-results)
   - 3.1 [The directed network](#31-the-directed-network)
   - 3.2 [Mapping to undirected simple network](#32-mapping-to-undirected-simple-network)
4. [References](#references)

---

## 1. Introduction

Statistical analysis of earthquakes has been an active field of research [1] thanks to the vast amount of data available about seismic activity. Within this field, the approach of complex network theory has also been of interest, and it has been shown that the earthquake network constructed from a time series of seismic activities can show a power-law degree distribution [2, 3]. In principle, the aftershocks after a major earthquake come back to the same spatial vertex and are responsible for preferential attachment and the emergence of a scale-free network. The network construction method introduced in [2], and elaborated in the next section, has been used to construct the earthquake networks of Japan, Iran, and California [3], and also Chile [4]. I think this method can be helpful to study the temporal and spatial correlation of seismic faults by studying the degree distribution of the network, its clustering coefficient, and specifically its assortativity coefficient. In this project, I construct the earthquake network of the Iranian plateau and analyse its properties.

The Iranian plateau is a part of the Eurasian plate, wedged between the Indian plate from the east and the Arabian plate from the south. This region is one of the most seismically active regions in the world, with hundreds of earthquakes per year. I classify the active areas of the plateau into two groups according to the type of faults:

1. **Bordering regions** — the seismically active regions at the borders of the plateau: the region along the Alborz mountains and further north in the Caspian Sea, the region along the Zagros mountains in the west and south, and the eastern region in Pakistani Baluchistan.
2. **Central regions** — the active region in the middle of the plateau, located in the central and eastern part of Iran.

The reason behind this classification is that the first group is related to the tectonic pressure applied to the plateau by the Arabian and Indian plates, while the second group is related to cracks inside the plateau produced by the combination of the pressures applied by these two plates. This classification is applied to the construction of the network, so that the vertices of the network are grouped into two classes, which then enables me to study the assortative mixing of the network.

## 2. Constructing the earthquake network

### 2.1 Data

![Figure 1](images/fig01_mathematica_code.png)

*Figure 1: Sample code in Mathematica to extract earthquake data.*

![Figure 2](images/fig02_events_per_year.png)

*Figure 2: Distribution of the number of annual events extracted from the Mathematica data server.*

The data I use in this project is the freely available data from the Mathematica research server, which of course is not a complete database of all actual events. Using a built-in Mathematica function, I can select a geographic region and a time period and extract the earthquake events that happened in that period within the selected region as a time series, where each event contains a geographic position and a time of occurrence. For example, the code in Figure 1 shows the earthquake events with magnitude higher than 5 on the Richter scale during 2018 so far (16 May).

The first analysis of the data checks whether it is uniformly distributed (besides natural fluctuations) over the time period of interest. As Figure 2 shows, the Mathematica data apparently lacks this property before 1976: the number of events is much smaller than in later years. It seems that either the database is incomplete for the earlier period, or the data is unavailable due to the lack of technology at the time. Hence the data I use covers the period **1/1/1976 – 11/5/2018** and includes all earthquakes with **magnitude higher than 2**. The number of events is **8114**, and the true number of events could of course be much higher. Figure 3 shows the distribution of earthquakes: purple circles are the most powerful earthquakes and green ones are the least powerful.

![Figure 3](images/fig03_earthquake_map.jpg)

*Figure 3: Spatial distribution of earthquakes with their magnitudes since 1976. The purple circles are the most powerful earthquakes (max = 7.8 M) and the green ones are the least powerful quakes.*

### 2.2 Method

To construct the earthquake network I follow the method introduced in [2]:

1. Divide the geographic area into equally sized square cells with size parameter $L$ and mark the center of each cell as a *potential vertex* of the network.
2. If an earthquake has happened within a given cell, the corresponding potential vertex becomes a *true vertex* of the network.
3. Link the vertices corresponding to successive events to draw the full network.

The resulting network is a **directed network with possible multi-edges and self-edges**. Importantly, to study the properties of this network I only look at the **out-degree** of the vertices.

It has been shown that the coarse-graining parameter $L$ plays an important role in the properties of the network: the network exhibits a power-law degree distribution for all $L$ greater than a universal scale $L_0$ [3]. According to this reference, $L_0$ depends on the latitudinal and longitudinal size of the area under study, such that

$$L_0 \sim 0.05 \times \sqrt{L_{lat} L_{lon}}.$$

This was the main issue in my project, since I did not find consistent information in the literature regarding the actual cell size used, or regarding this formula. After some effort I eventually opted for a cell size of **~50 km**.

The other issue is how to divide the area into equally sized cells. Since the area is a curved surface, simply dividing the latitudinal and longitudinal extent into equal degree bins does not give equally sized cells. So I first divide the latitudinal extent into **seven slices** and then divide each slice into cells of approximate size $L$. Therefore the number of cells differs between slices: the further north the slice, the fewer cells it contains. Figure 4 shows the slices and the cells within them, and Figure 5 shows the potential vertices. I then wrote code in Mathematica to filter the true vertices out of the potential ones, which gave **953 vertices** in the network. The resulting true vertices are shown in Figure 6.

![Figure 4](images/fig04_slices_grid.jpg)

*Figure 4: Dividing the area of study into seven slices and making grids to construct the cells within each one.*

![Figure 5](images/fig05_potential_vertices.jpg)

*Figure 5: Location of potential vertices on the map, Mercator projection.*

![Figure 6](images/fig06_true_vertices.jpg)

*Figure 6: Location of true vertices on the map, Mercator projection. The number of vertices is 953, of which class 1 has 826 vertices depicted as black diamonds plus the red vertices. Class 2 has 127 vertices depicted as blue circles. Vertices with the highest degrees are shown in red and are all members of class 1. The highest degrees are 154 (red circle), 113 (red diamond), 94 (red square), and 93 (red triangle).*

## 3. Results

### 3.1 The directed network

The adjacency matrix constructed from the data gives a directed network with **n = 953 vertices** and **m = 8113 edges**. Class 1 contains 127 vertices and class 2 has 826 vertices. A drawing of the graph is shown in Figure 7. The four highest out-degrees in the network are **154, 113, 94, 93**, all among the vertices of the first class, the bordering active region of the plateau.

> **Note:** the class sizes given here (class 1 = 127, class 2 = 826) are the reverse of those in the caption of Figure 6 (class 1 = 826, class 2 = 127). Both are reproduced as they appear in the original PDF.

![Figure 7](images/fig07_directed_network.png)

*Figure 7: A drawing of the directed network of the earthquakes of the Iranian plateau.*

I now focus on the (out-)degree distribution of the network. The degree distribution is shown as a histogram in Figure 8 (left), and the cumulative degree distribution is plotted on a log-log scale with logarithmic binning in Figure 8 (right). These plots clearly show that the network **does not have a power-law degree distribution**, though it is also not close to an Erdős–Rényi random network.

![Figure 8](images/fig08_degree_distribution.png)

*Figure 8: The degree distribution (left) and the log-log cumulative degree distribution (right).*

As mentioned, the literature shows that the earthquake networks of Iran, Japan, and California have power-law distributions. The presence of a power-law distribution and preferential attachment in the earthquake network is explained by the fact that the aftershocks of an earthquake happen in the same cell as the main quake, so many links go back to a single cell after a major earthquake. The fact that I do not observe a power-law distribution must therefore have something to do with a lack of data about aftershocks.

I evaluate this guess by looking at the annual number of self-edges in the network (Figure 9, left) and comparing it with reliable data on the aftershocks of an earthquake in the region in 2017 (source: Iranian Seismological Center, University of Tehran). The number of aftershocks of this single earthquake is of the order of 100, while no comparable number appears in the histogram of Figure 9. This leads me to conclude that my data is not very reliable. One may argue that the cell size might be too small to capture all aftershocks of an earthquake; however, I also checked a cell size of the order of 100 km and did not observe a power-law distribution either.

![Figure 9](images/fig09_selfedges_aftershocks.png)

*Figure 9: Number of self-edges per year extracted from my network (left), and frequency and magnitude distribution of the aftershocks of a powerful earthquake in 2017 whose data is supposed to be included in my data (right).*

#### Clustering coefficient

The mean clustering coefficient of the network,

$$C = \frac{1}{n}\sum_{i=1}^{n} c_i,$$

where $c_i$ is the local clustering coefficient of vertex $i$, is **C = 0.0893**. Compared with the average mean clustering coefficient of an ensemble of 10,000 random networks with the same numbers of vertices and edges, $C_{random} = 0.01789$, this earthquake network shows **much higher clustering** than a random network.

#### Assortativity

Finally, I look at the assortativity of the network with respect to the classification of the vertices described above. To calculate assortative mixing I use the formula given in the lecture, which is also available as a built-in function in Mathematica:

$$\frac{Q}{Q_{max}} = \frac{\sum_{i,j}\left(A_{ij} - \frac{K_i K_j}{2m}\right)\delta(c_i, c_j)}{2m - \sum_{i,j}\frac{K_i K_j}{2m}\,\delta(c_i, c_j)} \tag{1}$$

where $A_{ij}$ are the elements of the adjacency matrix, $K_i$ are the out-degrees of the vertices, $m$ is the number of edges, and $c_i$ are the two classes of vertices. For this network with two vertex classes this gives **Q/Q<sub>max</sub> = 0.1423**, which shows a slight tendency for links to form within the same class of vertices. This may not be surprising given the presence of aftershocks.

### 3.2 Mapping to undirected simple network

It is also interesting to map the directed network to a much simpler undirected network. To do so, I ignore all self-edges and multi-edges in the adjacency matrix and make the matrix symmetric, giving an undirected network in which two vertices are linked whenever they correspond to successive events. The degree distribution and cumulative degree distribution of the resulting network are shown in Figure 10. This network has **n = 953 vertices** and **m = 5914 edges**.

![Figure 10](images/fig10_undirected_degree_distribution.png)

*Figure 10: The degree distribution of the undirected network (left) and the log-log cumulative degree distribution of the undirected network (right).*

Comparing Figures 8 and 10, the fraction of low-degree vertices is reduced in the undirected network, and the degree distribution moves further away from a power law. This can be understood by noting that the aftershocks (a kind of preferential attachment) have been ignored in this network.

The assortative mixing of this network is also reduced, to **Q/Q<sub>max</sub> = 0.1174**. This still shows a tendency for successive quakes to happen within the same class. My intuition is that this tendency could result in an accumulation of stress within the faults of class 2: each earthquake in class 1 puts some stress on class 2, but this increased stress is not released at the same rate as events in class 1. In fact, some of the deadliest and most powerful earthquakes in Iran have happened within class 2 (Tabas 1978, Bam 2003, …).

A summary of the properties of this network is presented in Figure 11.

![Figure 11](images/fig11_network_properties.png)

*Figure 11: Properties of the undirected earthquake network.*

### Summary of results

| Property | Directed network | Undirected simple network |
|---|---|---|
| Vertices (n) | 953 | 953 |
| Edges (m) | 8113 | 5914 |
| Power-law degree distribution | No | No (further from power law) |
| Mean clustering coefficient C | 0.0893 (random: 0.01789) | — |
| Assortativity Q/Q<sub>max</sub> | 0.1423 | 0.1174 |

## References

1. Phys. Rev. Lett. **94**, 048501 (2005); Phys. Rev. Lett. **92**, 108501 (2004); Phys. Rev. Lett. **90**, 188501 (2003).
2. S. Abe and N. Suzuki, "Complex-network description of seismicity", *Nonlin. Processes Geophys.* **13**, 145–150 (2006).
3. S. Abe and N. Suzuki, "Determination of the scale of coarse graining in earthquake networks", *EPL (Europhysics Letters)* **87**, 48008 (2009).
4. D. Pasten, S. Abe, V. Munoz, N. Suzuki, arXiv:1005.5548 (2010).
