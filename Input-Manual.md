A QuasiMolto input can contain up to five top-level blocks:

* ```mesh```
* ```geometry```
* ```delayed neutron precursors```
* ```materials```
* ```parameters``` 

The remainder of this guide will describe supported inputs in each block, as well as default options where applicable.

* * *


# ```mesh:```

| input | units | required | description | default | type   |
|:------|:-----:|:--------:|:------------|:-------:|:-------:|
| `R:`  | cm | :white_check_mark: | outer radius of reactor| - | scalar |
| `Z:`  | cm | :white_check_mark: | axial height of reactor| - | scalar |
| `dr:` | cm | :white_check_mark: | uniform spatial discretization length of radial dimension| - | scalar |
| `dz:` | cm | :white_check_mark: | uniform spatial discretization length of axial dimension| - | scalar |
| `dt:` | s | | uniform time discretization | 0.1 | scalar |
| `T:`  | s | | end time of simulation | 10.0 | scalar |

### Notes
* The `dt` and `T` options are only used in time-dependent modes.
* Only uniform meshes are supported at this time.

* * *

# `geometry:`

The geometry block accepts `background` and `region` subblocks.
Subblocks are processed in order of appearance in the input file. 

### `background`:

* This subblock defines a material on the entire spatial domain.

| input | units | required | description | type |
|:------|:-----:|:--------:|:------------|:----:|
| `material:` | - | :white_check_mark: | name of material defined in `materials` block | string |

### `region`:

* This subblock defines a material on a specified domain.

| input | units | required             | description | type |
|:------|:-----:|:--------:            |:------------|:----:|
| `material:` | - | :white_check_mark: | name of material defined in `materials` block| scalar |
| `inner-r:` | cm | :white_check_mark: | inner radial boundary of region| scalar |
| `outer-r:` | cm | :white_check_mark: | outer radial boundary of region| scalar |
| `upper-z:` | cm | :white_check_mark: | upper axial boundary of region | scalar |
| `lower-r:` | cm | :white_check_mark: | lower axial boundary of region | scalar |

* * *

# `delayed neutron precursors:`

| input | units | required           | description            | default | type   |
|:------|:-----:|:------------------:|:-----------------------|:-------:|:-------:|
| `betas:`  | unitless    |  | group-wise delayed neutron precursor fractions| [0.00021, 0.00142, 0.00128, 0.00257, 0.00075, 0.00027]       | vector |
| `lambas:` | s<sup>-1</sup>  |  | group-wise delay neutron precursor decay constants| [0.012375, 0.03013, 0.111774, 0.301304, 1.13607, 3.01304]       | vector |

### Notes

* The sizes of `betas:` and `lamdas:` input vectors should be identical.
* Default values taken from:
    
    P. N. Haubenreich et al. _MSRE Design and Operations Report. Part III. Nuclear Analysis._ Tech. rep. ORNL-TM-730. Oak Ridge National Laboratory, 1964.

* * *

# `materials:`

* The material block is composed of as many subblocks as there are unique materials in the problem. The names of the materials subblocks are the identifiers used in the `background` and `region` subblocks.

* Although the generic `material name:` is used here, users should choose descriptive and unique subblock titles for each material.

### `material name:`

| input  | units | required           | description            | type    |
|:------ |:-----:|:------------------:|:-----------------------|:-------:|
| `sigT:`|  cm<sup>-1</sup>   | :white_check_mark: | group-wise total cross section(s) | vector |
| `sigS:`|  cm<sup>-1</sup>    | :white_check_mark: | group-wise scattering cross section(s) | vector |
| `sigF:`|  cm<sup>-1</sup>   | :white_check_mark: | group-wise fission cross section(s) | vector |
| `neutron velocity:`  |  cm s<sup>-1</sup>  | :white_check_mark: | group-wise neutron velocities| vector |
| `nu:`  |  unitless   | :white_check_mark: | group-wise average number of neutrons born per fission event | vector |
| `chiP:`  |  unitless  | :white_check_mark: | probability of fission neutron being born in a particular energy group| vector |
| `chiD:`  |  unitless  | :white_check_mark: | probability of delayed neutron being born in a particular energy group | vector |
| `density:`  |  kg cm<sup>-3</sup>   | :white_check_mark: | mass density | scalar |
| `cP:`  |  J K<sup>-1</sup> kg<sup>-1</sup>    | :white_check_mark: | specific heat | scalar |
| `k:`  |  W m<sup>-1</sup> K<sup>-1<sup>    | :white_check_mark: | thermal conductivity | scalar |
| `omega:`  |  J fission<sup>-1</sup>   | :white_check_mark: | energy released per fission event | scalar |
| `material velocity:`  |  cm s<sup>-1</sup>   | :white_check_mark: | uniform, purely-axial flow velocity | scalar |
| `gamma:`  |  unitless    | :white_check_mark: | fraction of fission energy deposited in material (used to approximate heating from gamma irradiation in moderator) | scalar |

* Alternatively, the `sigT`, `sigS`, `sigF`, `nu`, `neutron velocity`, `chiP`, and `chiD` fields can be defined with temperature-dependent data defined in an separate `.yaml` file. 

| input  | units | required           | description            | type    |
|:------ |:-----:|:------------------:|:-----------------------|:-------:|
| `sigT file:`|  cm<sup>-1</sup>   | :white_check_mark: | group-wise total cross section(s) | `.yaml` file  |
| `sigS file:`|  cm<sup>-1</sup>   | :white_check_mark: | group-wise scattering cross section(s) | `.yaml` file  |
| `sigF file:`|  cm<sup>-1</sup>   | :white_check_mark: | group-wise fission cross section(s) | `.yaml` file  |
| `neutron velocity file:`  |  cm s<sup>-1</sup>   | :white_check_mark: | group-wise neutron velocities| `.yaml` file  |
| `nu file:`  |  unitless   | :white_check_mark: | group-wise average number of neutrons born per fission event | `.yaml` file  |
| `chiP file:`  |  unitless  | :white_check_mark: | probability of fission neutron being born in a particular energy group| `.yaml` file  |
| `chiD file:`  |  unitless  | :white_check_mark: | probability of delayed neutron being born in a particular energy group | `.yaml` file |

### Notes

* The number of neutron energy groups to model is inferred from the length of the nuclear data vectors specified. 
* For an `N` group problem, the `sigS:` vector will be of length `N`<sup>2</sup> to accept a flattened scattering matrix. The first entry corresponds to the within-group scattering in the fastest energy group.

* * * 

# `parameters:`

* This block is used to set a variety of options including solve mode, boundary conditions, and initial conditions. 

### `bcs:` (default: `goldin`)

* This field can be used to to specify the upper, lower, and outer boundary conditions, and also determines whether transport coupling is enabled. 

| options | description |
|:------|:-----|
| `goldin` | Use transport-coupled Gol'din boundary conditions at the MGLOQD and ELOT levels.| 
| `p1`| Use P<sub>1</sub> boundary conditions at the MGLOQD and ELOT levels. This option turns off transport coupling. |
| `reflective`| Use reflective boundary conditions at the MGLOQD and ELOT levels. This option turns off transport coupling.|
| `flux`| Use Dirichlet boundary conditions for the flux at the MGLOQD and ELOT levels. This option turns off transport coupling. |

### Related fields

* When `bc: flux` is used, the Dirichlet conditions can set using the following fields:

| input | description | type |
|:------|:-----|:---:|
| `lower scalar flux bc:` | group-wise values for scalar flux on lower boundary | vector |
| `upper scalar flux bc:`| group-wise values for scalar flux on upper boundary | vector |
| `outer scalar flux bc:`| group-wise values for scalar flux on outer boundary| vector |

### Notes

* Formal definitions for the Gol'din and P<sub>1</sub> boundary conditions can be found in:

    A. J. Reynolds, “A Multilevel Nonlinear Projective Method for Circulating Fuel Reactor Kinetics,” PhD Thesis, Oregon State University (2020).
    
* * *

### `solve type:` (default: `steady_state`)

* This field specifies the whether a solve is steady state, transient, or somewhere in between. 

| options | description |
|:------|:-----|
| `steady_state` | Perform a steady state solve. | 
| `transient` | Perform a transient solve. | 
| `steady_state_then_transient` | Perform a steady state solve, and use  that solution for the initial condition of a transient solve. | 
| `steady_state_then_pseudo_transient` | Perform a steady state solve, and use that solution for the initial condition of a pseudo-transient solve. In the pseudo-transient model, time derivatives are present in the heat transfer and delayed neutron precursor balance equations, while the neutron transport and quasidiffusion equations are solved with steady state models. This solve type is useful for modeling start-up and coast-down reactivity transients. | 

* * *

### `flux limiter:` (default: `superbee`)

* This field specifies which flux limiter to use for modeling advection in the heat transfer and delayed neutron precursor balance equations.

| options | description |
|:------|:-----|
| `upwind` | first-order accurate scheme, introduces numerical diffusion| 
| `lax-wendroff` | second-order accurate scheme, can introduce dispersive effects (i.e., ringing) near large gradients | 
| `superbee` | second-order accurate scheme in regions with small gradients, reverts to a first-order accurate scheme in regions with large gradients to avoid dispersive effects| 

* * *

### `mod irradiation:` (default: `volume`)

* This field specifies how to model gamma heating in moderating material. Moderating material is defined as any material where the fission cross section is 0.

| options | description |
|:------|:-----|
|`volume`| Calculate the total energy deposited in the fuel volume, and _uniformly_ deposit a fraction `gamma` of that energy in the moderating material, where `gamma` is defined on a per-material basis. |
|`grey`| Calculate the total energy deposited in the fuel volume, and deposit a fraction `gamma` of that energy in the moderating material, where `gamma` is defined on a per-material basis. Energy deposition is shaped by the grey group flux at the ELOT level. |

* * *

## Initial conditions

| input  | units | description            | default | type   |
|:------ |:-----:|:------------------|:------:|:------:|
| `initial flux:`|  cm<sup>-2</sup> s<sup>-1</sup>   | uniform group-wise initial flux(es) | vector of 0.0 | vector |
| `initial core dnp concentration:`|  cm<sup>-3</sup>   | uniform initial delayed neutron precursor concentration in reactor core for all precursor groups | 0.0 | scalar |
| `initial recirc dnp concentration:`|  cm<sup>-3</sup> | uniform initial delayed neutron precursor concentration in recirculation loop for all precursor groups | 0.0 | scalar |

* * *

## Heat transfer boundary conditions

| input  | units | description            | default | type   |
|:------ |:-----:|:-----------------------|:------:|:------:|
| `wall temp:`|  K   | uniform wall temperature | 922.0 | scalar |
| `inlet temp:`|  K  | uniform inlet temperature | 922.0 | scalar |

* * *

## Flux normalization

| input  | units | description            | default | type   |
|:------ |:-----:|:-----------------------|:------:|:------:|
| `rated power:`|  watts   | Power for scaling grey group scalar flux.  | - | scalar | 
| `flux normalization:`|  unitless  | Normalization factor for grey group scalar flux. The grey group flux will be scaled so that it volume-integrates to this value. | 1.0 | scalar |

### Notes

* If the flux normalization and rated power options are both present, the rated power specification will be used for normalization.

* * *

## Convergence criteria and solver options

| input                  | description                                        | default    | type   |
|:------                 |:-----------------------                            |:------:    |:------:|
| `eps flux:`            | Absolute convergence criteria for flux.        |   1e-6     | scalar | 
| `eps temp:`            | Absolute convergence criteria for temperature. |   1e-6     | scalar | 
| `eps keff:`            | Absolute convergence criteria for eigenvalue.  |   1e-8     | scalar | 
| `relax factor ELOT:`   | Relaxation factor from 0 to 1 for coupling between ELOT and MGLOQD levels. Values closer 1 to encourage more frequent exchange of information between the ELOT and MGLOQD levels. |   3E-4    | scalar | 
| `relax factor MGLOQD:` | Relaxation factor from 0 to 1 for coupling between MGLOQD and MGHOT levels. Values closer 1 to encourage more frequent exchange of information between the MGLOQD and MGHOT levels. |   3E-4     | scalar | 

### Notes

* Setting the relaxation factors to 0.0 will produce a fixed point iteration scheme, where solves at inner levels are converged to the absolute criteria before moving to an outer level. 
* The default relaxation factors were found to minimize solve time for a toy, channel-type circulating fuel reactor. 

* * *

## Output options

| input              | description                             | default    | type      |
|:------             |:-----------------------                 |:------:    |:------:   |
| `output directory` | base directory for outputs              |`output/`   | string    | 
| `output interval`  | interval at which to write outputs      | 1          | scalar    | 
| `output keff only` | only write eigenvalue                   | `false`    | boolean   | 
| `verbose`          | write additional information to console | `false`    | boolean   | 

### Notes

* As an example of usage, using `output interval: 10` will result in the solution being saved to the output directory every 10 steps. 
* Using the `output keff only` option will significantly reduce the size of the output directory. 

* * *
