
```
# open julia
$ julia

# go to REPL mode (read, evaluate, print, loop)
julia> ]

# activate environment
pkg> activate .

# install packages following own manifest file
pkg> instantiate

# import revise package
julia> using Revise

# include module (changes in module are automatically synchronized)
julia> includet("src/logvar.jl") 
```