Lava parcels are represented by elliptical lobes having a constant area and a prescribed thickness (i.e. the volume is fixed).


The geometry of the a new elliptical parcel l<sub>i</sub> (the lobe) is defined by the eccentricity e<sub>i</sub> and by the azimuthal orientation of the major axis of the ellipse az<sub>i</sub>''. Lobe position, instead, is defined by the geographic coordinates (x<sub>i</sub>,y<sub>i</sub>) of the center of the ellipse (c<sub>i</sub>) representing the parcel. 

The first parcel is set on the vent, then each parcel buds from the edge of a parcel (denoted as parent parcel), which has been already set. The point where the new parcel will bud (budding point, bp) is determined according to the following steps:

1. A preliminary direction az<sub>i</sub> is given by the direction from the center of the parent lobe (c<sub>p</sub>) to the point of minimum elevation on the boundary of the elliptical parcel;
2. A random perturbation ε<sub>az</sub>, with a probability distribution defined as a function of the local slope, is added to az<sub>i</sub> resulting in a new preliminary orientation az<sub>i</sub>'. 
3. An inertial factor accounting for the orientation of the parent lobe (az<sub>p</sub>) is considered, resulting in the final orientation az<sub>i</sub>''=f(az<sub>i</sub>',az<sub>p</sub>). This final direction from the center of the parent lobe determines on its boundary the budding point b<sub>p</sub>. 

![](https://raw.githubusercontent.com/demichie/MrLavaLoba/master/images/steps.png)

Finally, the eccentricity e<sub>i</sub> of the budding lobe is defined as a function of the slope from the center of the parent lobe to the budding point bp, defined as the intersection between the boundary of the parent lobe and the ray from the center of the lobe with direction az<sub>i</sub>''. The steeper the slope the larger the eccentricity, with circular lobes forming over a flat topography. We remark here that while the eccentricity of the lobes changes as a function of the slope, the area and the thickness are fixed (unless otherwise stated in the input settings).