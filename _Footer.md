**Introduction**

Cancer is one of the major causes of death all over the world. Conventional chemotherapeutic treatments involve intravenous injection of drugs which is less effective especially in the case of treatment of brain tumours because of the blood brain barrier, which stops the cytotoxic drugs from penetrating the tumour. Also, since the cytotoxic drugs kills any rapidly dividing cells, it causes a lots of other side effects in different parts of the body like bone marrow suppression, hair loss, etc. Hence, an alternative method called Convection enhanced delivery (CED) is used where the drugs are directly infused into the interstitial space of the brain tumour. This helps in bypassing the blood brain barrier and since the drug is directly administered in the lesion, the chances of it having side effects in other parts of the body is also heavily reduced.

Tumours beyond a few millimetres in size can also start forming vascular network for the supply of nutrients, oxygen and other important products needed for their growth. This process is called angiogenesis and is one of the major ways through which the tumour metastasises i.e., spreads in other parts of the body. Anti-angiogenic drugs like Bevacizumab reduce these vasculature through various ways like pruning vessels, blocking angiogenesis, etc.

***

**Methods**

In this project, realistic heterogeneous nature of human brain tumour has been taken into account. The heterogeneous parameters were obtained from from DCE-MRI data. A computational model of brain tumour was developed in an open-source CFD simulation software, OpenFOAM. Then all the parameters obtained were imported into it in voxel wise manner . The infusion was done at the site with highest plasma volume fraction.  The simulation was run for four different cases: (i) Only Cytotoxic (Temozolomide) drug, (ii) Cytotoxic and Anti-angiogenic (Bevacizumab) drug, (iii) Liposome encapsulated Cytotoxic drug and (iv) Liposome encapsulated cytotoxic and Anti-angiogenic drug.

Then, all the cases were compared to analyse the effects of combination treatment as well as that due to introduction of nanoparticles. Since the study was conducted in realistic heterogeneous medium of brain tumour, its effects were also analysed.


***
Mathematical Model
The tumour and its surrounding tissue are treated as porous media. Each point in this media has three compartments namely extracellular space (ECS), intracellular space (ICS) and blood vessels.

Interstitial fluid pressure (IFP) is calculated through continuity equation expressed as:
, At infusion site								         (1a)
, At all other sites			         (1b)
where, , Q is infusion rate Vinf is infusion voxel volume.
Here stands for rate transfer constant between plasma and extracellular space. The first term on right hand side of Eq. (1) represents the source term due to tissue vasculature. A voxelized has been incorporated into the model to simulate the heterogeneous environment of the tumour. The values were normalized by average values () to scale the fluid filtration rate per unit volume in the continuity equation. The second term corresponds to sink term due to lymphatic vessels. These source and sink terms come from Starling’s law 

Interstitial fluid velocity (IFV) is calculated through Darcy’s law, which is most commonly used for steady state transport of incompressible flow in porous media. It is expressed as:
												 (2)

The accumulation of free drugs in ECS is determined by release from liposomes, diffusion and convection in interstitial fluid flow, blood drainage, binding with proteins, and enzymatic and non-enzymatic reactions. Therefore, the availability of free drugs can be calculated by: 
 					           (3)
where,  is the apparent velocity of interstitial fluid.  is the free drug apparent diffusivity in the interstitial fluid.   is the apparent elimination rate. is volume fraction of extra cellular space and is  volume fraction of intracellular space  is the free drug elimination rate due to enzymatic and non-enzymatic reactions.  b is the blood drainage rate, contributed by the vascular permeability.  is a parameter that depends on the drug binding with proteins and partitioning among each tissue compartment.

The bioavailability of bevacizumab in tissue ECS is determined by diffusion and convection in the interstitial fluid and elimination and is expressed as:
 							 (4)
where, 

The Anti-angiogenic effect induced by bevacizumab can be described by:
								 (5)
where, φ is the variation scale of microvascular density. 
