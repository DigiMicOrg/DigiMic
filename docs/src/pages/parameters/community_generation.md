# Structured community generation

MiCRM provides generators for modular consumer uptake and directional resource
leakage. Each uptake row sums to one. Each leakage row sums to `λ`, the total
fraction of consumed resource that is leaked.

The public generator methods use keyword arguments, while `generate_params`
expects a callback accepting `(N, M, kw)`. The local adapters below translate
that callback dictionary into the generator interfaces.

```@example community_generation
using MiCRM
using Random

Random.seed!(1234)

# These adapters satisfy generate_params' (N, M, kw) callback contract.
modular_uptake_generator(N, M, kw) = MiCRM.Parameters.modular_uptake(
    N,
    M;
    N_modules=kw[:N_modules],
    s_ratio=kw[:s_ratio],
)
modular_leakage_generator(N, M, kw) = MiCRM.Parameters.modular_leakage(
    M;
    N_modules=kw[:N_modules],
    s_ratio=kw[:s_ratio],
    λ=kw[:λ],
)

parameters = MiCRM.Parameters.generate_params(
    12,
    8;
    λ=0.3,
    N_modules=4,
    s_ratio=8.0,
    f_u=modular_uptake_generator,
    f_l=modular_leakage_generator,
)

@assert size(parameters.u) == (12, 8) # hide
@assert size(parameters.l) == (8, 8) # hide
@assert all(isapprox.(sum(parameters.u; dims=2), 1.0)) # hide
@assert all(isapprox.(sum(parameters.l; dims=2), 0.3)) # hide
nothing # hide
```

```@docs
MiCRM.Parameters.modular_uptake
MiCRM.Parameters.modular_leakage
```
