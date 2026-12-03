# Experimental stressor utilities

!!! warning "Experimental API"
    The stressor utilities are tested but remain experimental. Their state and
    parameter conventions may change before a stable package release.

`MiCRM.Stressors` extends the default consumer-resource dynamics with one
scalar stressor state. The current implementation expects the state ordering

```math
[C_1, \ldots, C_N, R_1, \ldots, R_M, S]
```

and the following extra entries in `parameters.kw`:

| Key | Contract |
| --- | --- |
| `S_ind` | Index of the stressor, currently `N + M + 1` |
| `γ` | Length-`N` vector of consumer sensitivities |
| `d` | Scalar stressor rate in ``\frac{dS}{dt} = d\,S`` |

The stressor growth callback subtracts ``C_i S \gamma_i`` from consumer
growth. The extrinsic callback assigns the stressor derivative, so it must be
passed alongside the growth callback:

```@example stressor
using MiCRM
using OrdinaryDiffEq
using Random

Random.seed!(1234)
N, M = 2, 2
S_ind = N + M + 1
parameters = MiCRM.Parameters.generate_params(
    N,
    M;
    λ=0.3,
    S_ind=S_ind,
    γ=[0.1, 0.2],
    d=-0.5,
)

function stressor_rhs!(du, u, p, t)
    MiCRM.Simulations.dx!(
        du,
        u,
        p,
        t;
        growth! = MiCRM.Stressors.growth_MiCRM_stressor!,
        extrinsic! = MiCRM.Stressors.stressor!,
    )
end

initial_state = vcat(ones(N + M), 1.0)
problem = ODEProblem(stressor_rhs!, initial_state, (0.0, 0.1), parameters)
solution = solve(problem, Tsit5())

@assert solution.t[end] == problem.tspan[end] # hide
@assert all(isfinite, solution.u[end]) # hide
nothing # hide
```

## Dynamics

```@docs
MiCRM.Stressors.growth_MiCRM_stressor!
MiCRM.Stressors.stressor!
```

## Equilibrium sensitivity and reduction

`calc_sensitivity` assumes the solution's terminal state is an equilibrium and
that exactly one stressor state follows all resources. It returns sensitivities
for extant consumers followed by all resources; it omits extinct consumers and
the stressor itself.

`remove_extinct` is also stressor-specific. It returns a remade `ODEProblem`,
updates `N`, `u`, `m`, `γ`, and `S_ind`, and sets the new time span to
`(0.0, 1e6)`.

```@docs
MiCRM.Stressors.calc_sensitivity
MiCRM.Stressors.remove_extinct
```

### Low-level sensitivity helpers

The following functions support `calc_sensitivity`. They are documented for
completeness but are implementation-level parts of the experimental API; prefer
`calc_sensitivity` unless constructing a specialised analysis.

```@docs
MiCRM.Stressors.dRdS
MiCRM.Stressors.dCdS
```
