### Mathematical and Theoretical Approach

As part of the study involving the keycube and its resistance to shoulder surfing attacks (SSA), we aimed to determine precisely how it performs in a 3D environment. To replicate a realistic scenario the keycube might encounter in a production state, we used a simplified cuboid to represent the keycube and generated random viewpoints based on realistic data extracted from real-life examples.

The method used is a pure mathematical description of different scenarios simulated based on the data to be extracted. We aimed to determine various indicators that could prove useful to the study. These indicators include:

- **Polar Angles (Phi/Theta):** Used to locate the different viewpoints around the keycube. These angles are crucial for further calculations related to the visibility and outside angles.
- **Outside Angles:** Generated from each viewpoint to each of the six faces of the keycube. These angles are used to determine each face's visibility and the visible surface area.
- **Visibility Index:** A measure combining the total visible surface area and the number of visible faces from each viewpoint to quantify how well a viewpoint can see the keycube.

Each indicator was chosen considering the current and future needs of the study.

#### 1. Viewpoint Position Calculation

During the first part of the calculation, we determined the positions of the viewpoints based on the center of the cube. We generated a sufficient number of viewpoints to ensure the precision of the results. The viewpoints were generated in steps of 5 degrees, ensuring a comprehensive coverage around the keycube.

The coordinates of each viewpoint (x, y, z) are determined using the following transformations from spherical coordinates:
- x = r sin(Φ) cos(Θ)
- y = r sin(Φ) sin(Θ)
- z = r cos(Φ)

where r is the radius (distance from the cube center to the viewpoint), Φ (phi) is the polar angle, and Θ (theta) is the azimuthal angle.

![image](https://github.com/keycube/k3-ssa/assets/98585391/401ab835-2c45-4321-b924-82cf90dd854d)

#### 2. Outside Angle Calculation

For each face of the keycube, we calculated the outside angle of the observer’s line of sight. The visibility of a face depends on the angle between the observer's direction and the normal vector of the face. If the dot product of these vectors is negative, the face is considered visible.

The outside angle Θ<sub>o</sub> can be determined using the formula:
Θ<sub>o</sub> = 180° - Θ<sub>i</sub>

where Θ<sub>i</sub> is the incidence angle calculated using:
cos(Θ<sub>i</sub>) = V⃗·N⃗ ⁄ |V⃗||N⃗|

where V⃗ is the vector from the viewpoint to the face center, and N⃗ is the normal vector of the face. If cos(Θ<sub>i</sub>) < 0, the face is visible to the observer, and Θ<sub>o</sub> is calculated accordingly.

<img alt="aoi" src="https://github.com/keycube/k3-ssa/assets/98585391/8e87cc72-43ac-4bb2-8938-38dc53f5bab5">

#### 3. Visibility and Surface Area Calculation

Once the visibility of each face is established, the visible surface area of each face can be calculated based on the outside angle. For a face that is visible, the visible surface area A<sub>v</sub> is:
A<sub>v</sub> = A cos(Θ<sub>i</sub>)
where A is the total area of the face.

#### 4. Visibility Index Calculation

To calculate a visibility index from each viewpoint, we define the visibility index as a measure that combines the total visible surface area and the number of visible faces. This index helps quantify how well a viewpoint can see the cube.

The steps to calculate the visibility index are as follows:

1. **Normalisation:**
   - Normalise the total visible surface area by dividing it by the maximum total visible surface area observed.
   - Normalise the number of visible faces by dividing it by the maximum possible number of visible faces (which is 6 for a cube).

2. **Visibility Index Calculation:**
   - Calculate the visibility index as a weighted sum of the normalised total visible surface area and the normalised number of visible faces.

Mathematically, the visibility index V can be expressed as:
V = w<sub>1</sub> (A<sub>v</sub> ⁄ A<sub>v<sub>max</sub></sub>) + w<sub>2</sub> (N<sub>v</sub> ⁄ 6)

where:
- A<sub>v</sub> is the total visible surface area from the viewpoint.
- A<sub>v<sub>max</sub></sub> is the maximum total visible surface area observed.
- N<sub>v</sub> is the number of visible faces from the viewpoint.
- w<sub>1</sub> and w<sub>2</sub> are the weights assigned to the normalised total visible surface area and the normalised number of visible faces, respectively.

#### 5. Simulation and Data Collection

To simulate the visibility of the keycube’s faces from various observation points, we calculated the outside angles, visible surface areas, and the number of visible faces for each viewpoint. This data helps in understanding the extent to which each face is exposed to potential shoulder surfing attacks.

The following steps summarise the simulation process:
1. Generate a set of viewpoints around the keycube using spherical coordinates in 5-degree steps.
2. Calculate the vector from each viewpoint to the center of each face of the keycube.
3. Determine the incidence and outside angles for each face from each viewpoint.
4. Assess the visibility of each face and compute the visible surface area for visible faces.
5. Normalise the total visible surface area and number of visible faces.
6. Calculate the visibility index for each viewpoint.
7. Aggregate the data to analyse the total visible surface area, the number of visible faces, and the visibility index from each viewpoint.

### Interpretation of Results

#### 1. Visibility Analysis

By calculating the visibility of each face from different viewpoints, we can determine which faces are most exposed to potential shoulder surfing attacks. Faces that frequently show higher visible surface areas across multiple viewpoints are more vulnerable. The keycube's 3D design inherently offers some protection by requiring an observer to change their position to view different faces, unlike a 2D surface which can be fully visible from a single viewpoint.

#### 2. Outside Angle Impact

The outside angles provide insight into how much of each face is visible from various angles. Smaller outside angles indicate greater visibility, while larger angles suggest that the face is less exposed. This analysis helps in understanding the angles at which the keycube should be positioned to minimise visibility from common observation points.

#### 3. Total Visible Surface Area

Summarising the total visible surface area for all faces from each viewpoint allows us to identify the viewpoints with the highest risk of observation. By plotting these data points, we can visualise the zones around the keycube that are more susceptible to SSA and strategically place the keycube in a way that reduces exposure.

#### 4. Number of Visible Faces

The number of visible faces from each viewpoint helps quantify the overall exposure of the keycube. Fewer visible faces from a given viewpoint indicate higher security, as the observer would need to move to see more of the keycube, thereby increasing the difficulty of a successful SSA.

#### 5. Visibility Index

The visibility index provides a comprehensive measure that combines the total visible surface area and the number of visible faces. Higher visibility index values indicate viewpoints where the keycube is more exposed, and lower values indicate more secure viewpoints. By analysing the visibility index, we can identify optimal orientations and configurations for the keycube to enhance security.

### 6. Graphical Representation

To further enhance the understandability of the study, we included both 2D polar representations and 3D graphical visualisations of the data. These visualisations help in better comprehending the exposure of the keycube from various viewpoints.

- **Polar Representation:** This visualisation shows the distribution of visibility index values around the keycube in a 2D plane, providing a clear overview of high-risk zones.
- **3D Graphical Representation:** This visualisation displays the keycube in a 3D space with color-coded visibility index values, offering an intuitive understanding of how the keycube's exposure changes with observer positions.

![image](https://github.com/keycube/k3-ssa/assets/98585391/d607d737-02ce-4ed4-9654-f6f75b398f81)

### Conclusion

Interpreting these results, we aim to assign individual values to each zone around the keycube based on their visibility score and visibility index. This crucial step will help us reach a sensible conclusion related to the usability of the keycube in real-life scenarios and common environments under high risk of SSA. By analysing these values and visualisations, we can determine the most secure orientations and configurations for the keycube, optimising its design for enhanced protection against shoulder surfing attacks.

<img alt="results-table" src="https://github.com/keycube/k3-ssa/assets/98585391/1717d8fb-774d-4fa7-8cf2-a4f5bd056807">

### References

1. [Angle of Incidence (AOI) - MeetOptics](https://www.meetoptics.com/academy/angle-of-incidence#how-are-the-angle-of-incidence-reflection-and-refraction-related)