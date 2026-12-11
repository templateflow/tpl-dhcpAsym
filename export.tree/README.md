# Neonatal cortical surface atlas using Multimodal Surface Matching in the Developing Human Connectome Project (2018)

Weekly templates of the cortical surface of the newborn brain, from 36 to 44 weeks of postmenstrual
age, built by Bozek et al. (2018) for the developing Human Connectome Project (dHCP) from the
surfaces of 270 infants, aligned with Multimodal Surface Matching (MSM; Robinson et al., 2014, 2018).
For each week and hemisphere: white, pial, midthickness, very inflated and spherical surfaces, maps
of sulcal depth, curvature, thickness and T1w/T2w ratio, and a parcellation into 16 cortical regions
with its probability map. The authors distribute them on the page "Cortical Surface Atlas (Bozek et
al.)" of the Biomedical Image Analysis Group of Imperial College London
(https://brain-development.org/brain-atlases/atlases-from-the-dhcp-project/cortical-surface-atlas-bozek/).
Each week is a cohort, with its own folder (`cohort-<N>/`). TemplateFlow's other dHCP templates are
dhcpSym, symmetric surface templates from 28 to 44 weeks that Williams et al. (2023) built anew, with
the same method, from a larger sample, and dhcpVol, a volumetric atlas of the same weeks.

## Participants

270 infants of the dHCP, imaged with the approval of the National Research Ethics Committee and the
written informed consent of their parents (Bozek et al., 2018). They were born at 28 to 42 completed
weeks of postmenstrual age (median 39), so some were born preterm, and scanned 1 to 80 days after
birth (median 3), at 35 to 44 completed weeks. The paper does not give their sex, nor the dHCP data
release they belong to. They were scanned in natural sleep on a Philips 3 T scanner in the neonatal
intensive care unit of the Evelina London Children's Hospital, with a 32-channel neonatal head coil.
The T2w images (TR 12 s, TE 156 ms) and the inversion recovery T1w images (TI 1740 ms, TR 4.8 s,
TE 8.7 ms) were acquired as sagittal and axial stacks of 0.8 × 0.8 × 1.6 mm slices and reconstructed
with motion correction to 0.5 mm isotropic.

Each weekly template weights the infants by the difference between their age at scan and the week
(adaptive kernel regression; Serag et al., 2012). For each week, Bozek et al. (2018) give the width
(σ) of its Gaussian kernel, adjusted to reach a target number of infants, and the number of infants
in its group. The groups overlap and weight their members unequally, so `tpl-dhcpAsym_cohorts.tsv`
gives the sample size as `n/a`.

| Cohort (weeks, postmenstrual) | Infants in the group | σ (weeks) |
|---|---|---|
| 36 | 195 | 1.64 |
| 37 | 195 | 1.31 |
| 38 | 195 | 1 |
| 39 | 198 | 0.77 |
| 40 | 196 | 0.64 |
| 41 | 197 | 0.73 |
| 42 | 195 | 0.9 |
| 43 | 195 | 1.18 |
| 44 | 195 | 1.5 |

## Methods

The infants' surfaces and maps come from the dHCP structural pipeline (Makropoulos et al., 2018), in
vertex correspondence; thickness is the distance between corresponding white and pial vertices, and
the cortical labels come from the volumetric segmentation. Each infant's surfaces were aligned
rigidly, by registering the infant's T2w image to an infant volumetric template, which "ensures all
neonatal surfaces have the same orientation and centering", then affinely to the adult Conte69 atlas
(fs_LR; Van Essen et al., 2012). The infants were then registered to the template with MSM, driven by
mean curvature, and the template recomputed, until it converged (the spheres' metadata name
iteration 30). The surfaces and maps are weighted averages of the infants', resampled to the template
mesh through these registrations. The templates were then de-drifted, and the scaling of the
alignment to the adult atlas removed (Bozek et al., 2018).

The parcellation holds 16 cortical regions per hemisphere of Draw-EM (Makropoulos et al., 2014):
each infant's labels were resampled to the template and averaged into a probability map per region,
and each vertex took its most probable region. The names are those of the cortical gray-matter
regions of dhcpVol's `desc-structures` table, with other keys. The GIFTI provenance of
`label-cortex_probseg` records additions of the regions' maps, which suggests it is their sum: it is
0 exactly where the parcellation is 0, and at most labelled vertices 1 within float32 rounding
(0.9999983 to 1.0000008). In six of the nine weeks (36, 37, 38, 40, 41 and 44), most of these
values are just below 1, so a threshold at exactly 1 drops them; in weeks 39, 42 and 43 most are at
or above 1.

The templates are not symmetric: Bozek et al. (2018) report left-right asymmetries, and a week's left
sphere and mirrored right sphere lie a median of 1.9 to 2.3 degrees apart. The mesh has fs_LR's 32k
triangles, but its vertices lie a median of 2.9 to 4.4 degrees (up to 10.8) from fs_LR's: these files
are not in fs_LR space, nor do they match dhcpSym's vertices (3.4 to 4.9 degrees apart). Neither the
authors nor TemplateFlow distribute a registration between these spheres. The code of MSM is at
https://github.com/ecr05/MSM_HOCR; Williams et al. (2023) name
https://github.com/jelenabozek/SurfaceAtlasConstruction as the surface atlas creation code their
study used.

## Files

The 198 files of the 32k mesh are the authors' files from `surface-template.zip` (folder
`templateDHCP/`), unchanged: each has the size and CRC-32 of its entry in the zip, which was last
modified on 2018-06-28. Mathias Goncalves added them to TemplateFlow
in February 2024 (templateflow/templateflow#164). None changed in December 2026.

Within each week and hemisphere, the white, pial, midthickness and very inflated surfaces do not share
a position: each sits at a translation of its own, its centroid 6 to 1,377 mm from the origin. In
cohort 37, left, the centroids are (88.2, -15.5, -32.9) mm for the white surface, (-78.2, -10.4, 13.7)
for the pial, (-1111.0, -25.1, 812.8) for the midthickness and (15.2, -4.1, -17.1) for the very
inflated. Their shapes agree: once each is centred, the pial surface lies 0.94 to 0.99 mm (RMS) from
the white, and the midthickness equals (white + pial) / 2 within 0.01 mm. The authors' files are the
same, although Bozek et al. (2018) say that the rigid pre-alignment of the infants' input surfaces
gives them "the same orientation and centering". No
source gives their intended position, and TemplateFlow does not move them: centre the surfaces of a
week before showing or combining them. All are in RAS orientation.

The two cohort-42 spheres are not the dHCP authors' files: they are, byte for byte, NiBabies'
`nibabies/data/atlases/mcribs/{lh,rh}.sphere.reg.dHCP42.surf.gii`
(https://github.com/nipreps/nibabies), which Mathias Goncalves added to NiBabies on 2023-06-15
(commit af0138a0a6, nipreps/nibabies#301). They are the fsaverage6 sphere (40,962 vertices), which
NiBabies held as the M-CRIB-S sphere `sphere.reg2` (Adamson et al., 2020), registered to this
template's week-42 sphere. NiBabies used them to carry a registration to M-CRIB-S over to that
sphere until its release 26.0.0 (September 2026), which registers M-CRIB-S surfaces directly to
fs_LR. NiBabies renamed them on 2023-12-20 (commit e1c1ee6063, "RF: Update template names") and
removed them, under the new names, on 2024-06-04 (commit 36b5562f93, "RM: Template files now
available in templateflow"). No one documents how the registration was made. Each sphere has a JSON
sidecar that credits NiBabies and gives as Authors the creators in NiBabies' `.zenodo.json`:
Goncalves M, Markiewicz CJ, Esteban O, Feczko E, Poldrack RA and Fair DA (see License).

TemplateFlow 2.0 renames `label.gii` to `dseg.label.gii`, `roi.shape.gii` to
`label-cortex_probseg.shape.gii` and `myelinmap.func.gii` to `myelinmap.shape.gii`, and drops
`desc-reg` from the cohort-42 spheres, which get a JSON sidecar each; the old names still serve the
same files. It records the ages as postmenstrual weeks (`template_description.json` gave months) and
adds `tpl-dhcpAsym_cohorts.tsv`.

| Files (in `cohort-<N>/`) | Content | Authors' file (`dHCP.week<N>.{L,R}.*`) |
|---|---|---|
| `hemi-{L,R}_den-32k_{white,pial,midthickness}.surf.gii` | Anatomical surfaces, 32,492 vertices (positions above) | `{white,pial,midthickness}.surf.gii` |
| `hemi-{L,R}_den-32k_veryinflated.surf.gii` | Very inflated surface | `very_inflated.surf.gii` |
| `hemi-{L,R}_den-32k_sphere.surf.gii` | The template sphere, radius 100 mm | `sphere.surf.gii` |
| `hemi-{L,R}_den-32k_{sulc,curv,thickness}.shape.gii` | Sulcal depth, mean curvature, thickness (mm) | `{sulc,curvature,thickness}.shape.gii` |
| `hemi-{L,R}_den-32k_myelinmap.shape.gii` | T1w/T2w ratio; 0 at 12 to 1,749 vertices per file, the larger counts mostly on the medial wall | `MyelinMap.func.gii` |
| `hemi-{L,R}_den-32k_dseg.label.gii` | Parcellation (label table in the file), 0 on the medial wall | `label.gii` |
| `hemi-{L,R}_den-32k_label-cortex_probseg.shape.gii` | Probability map whose provenance suggests the sum of the 16 regions' maps (see Methods) | `roi.shape.gii` |
| `hemi-{L,R}_space-fsaverage_den-41k_sphere.surf.gii` (cohort 42) | Registration sphere from NiBabies (above); its JSON sidecar credits NiBabies' authors | none |

## License

CC BY 4.0 (`CC-BY-4.0`, in `LICENSE`), for the whole template. For the files of the dHCP authors, it
is TemplateFlow's assertion, made when TemplateFlow added the template in February 2024
(templateflow/templateflow#164): the authors state no license, neither on their page nor in
`surface-template.zip`, and Bozek et al. (2018) give none. For the two cohort-42 spheres, it is the
release of NiBabies' authors, named in the spheres' JSON sidecars: NiBabies
(https://github.com/nipreps/nibabies) distributed them under the Apache License 2.0, the license of
its repository, and its authors release them under CC BY 4.0, as the rest of the template.

## References

- Adamson CL, Alexander B, Ball G, Beare R, Cheong JLY, Spittle AJ, Doyle LW, Anderson PJ, Seal ML,
  Thompson DK (2020). Parcellation of the neonatal cortex using Surface-based Melbourne Children's
  Regional Infant Brain atlases (M-CRIB-S). Sci Rep 10:4359. https://doi.org/10.1038/s41598-020-61326-2
- Bozek J, Makropoulos A, Schuh A, Fitzgibbon S, Wright R, Glasser MF, Coalson TS, O'Muircheartaigh J,
  Hutter J, Price AN, Cordero-Grande L, Teixeira RPAG, Hughes E, Tusor N, Baruteau KP, Rutherford MA,
  Edwards AD, Hajnal JV, Smith SM, Rueckert D, Jenkinson M, Robinson EC (2018). Construction of a
  neonatal cortical surface atlas using Multimodal Surface Matching in the Developing Human Connectome
  Project. NeuroImage 179:11-29. https://doi.org/10.1016/j.neuroimage.2018.06.018
- Makropoulos A, Gousias IS, Ledig C, Aljabar P, Serag A, Hajnal JV, Edwards AD, Counsell SJ,
  Rueckert D (2014). Automatic whole brain MRI segmentation of the developing neonatal brain. IEEE
  Trans Med Imaging 33(9):1818-1831. https://doi.org/10.1109/TMI.2014.2322280
- Makropoulos A, Robinson EC, Schuh A, Wright R, Fitzgibbon S, Bozek J, et al. (2018). The developing
  human connectome project: a minimal processing pipeline for neonatal cortical surface
  reconstruction. NeuroImage 173:88-112. https://doi.org/10.1016/j.neuroimage.2018.01.054
- Robinson EC, Jbabdi S, Glasser MF, Andersson J, Burgess GC, Harms MP, Smith SM, Van Essen DC,
  Jenkinson M (2014). MSM: a new flexible framework for Multimodal Surface Matching. NeuroImage
  100:414-426. https://doi.org/10.1016/j.neuroimage.2014.05.069
- Robinson EC, Garcia K, Glasser MF, Chen Z, Coalson TS, Makropoulos A, et al. (2018). Multimodal
  surface matching with higher-order smoothness constraints. NeuroImage 167:453-465.
  https://doi.org/10.1016/j.neuroimage.2017.10.037
- Serag A, Aljabar P, Ball G, Counsell SJ, Boardman JP, Rutherford MA, Edwards AD, Hajnal JV,
  Rueckert D (2012). Construction of a consistent high-definition spatio-temporal atlas of the
  developing brain using adaptive kernel regression. NeuroImage 59(3):2255-2265.
  https://doi.org/10.1016/j.neuroimage.2011.09.062
- Van Essen DC, Glasser MF, Dierker DL, Harwell J, Coalson T (2012). Parcellations and hemispheric
  asymmetries of human cerebral cortex analyzed on surface-based atlases. Cereb Cortex
  22(10):2241-2262. https://doi.org/10.1093/cercor/bhr291
- Williams LZJ, Fitzgibbon SP, Bozek J, Winkler AM, Dimitrova R, Poppe T, Schuh A, Makropoulos A,
  Cupitt J, O'Muircheartaigh J, Duff EP, Cordero-Grande L, Price AN, Hajnal JV, Rueckert D, Smith SM,
  Edwards AD, Robinson EC (2023). Structural and functional asymmetry of the neonatal cerebral cortex.
  Nat Hum Behav 7(6):942-955. https://doi.org/10.1038/s41562-023-01542-8
