+++
title = "Compiling Gleam to WebAssembly"
date = "2026-02-08"
[taxonomies]
categories=["projects"]
+++

For my Master's thesis, I built a Gleam compiler backend that produces WebAssembly binaries.

<div class="card">
 <h4>Links</h4>
 <hr>
 <p>
     <a href="https://github.com/tufteddeer/gleam-webassembly">Source Code on GitHub</a>
 </p>
 <p>
     <a href="https://tufteddeer.github.io/raytracing-gleam/">Demo</a>
 </p>
</div>

## The Gleam programming language

Gleam is a functional programming language released in 2019.
It's statically typed, inspired by Rust and Elm[^gleam1announcement].
Side effects are allowed, values are immutable.
Gleam features parametric polymorphism.

Gleam compiles to Erlang and JavaScript, making it suitable for both serverside and web frontend applications.

To learn more about Gleam, check out [gleam.run](https://gleam.run) and the [Gleam tour](https://tour.gleam.run/everything/).


## WebAssembly

WebAssembly, or Wasm, for short, is a binary format executed by a runtime environment.
It serves as a compile target for many languages such as C, Rust and Go.

The goal is to provide a universal format allowing portability, execution speed, memory safety and sandboxing.

Wasm can be used in webbrowsers or with popular JS runtimes like Deno or NodeJS (both of which are using the v8-Engine actually executing Wasm), but there are standalone runtimes like [ wasmtime ]( https://wasmtime.dev ).

## The compiler

The project is based on the original Gleam 1.9.1 compiler, which is written in Rust.
I developed an additional code generation backend that receives the _abstract syntax tree (AST)_ produced by the frontend and translates it into WebAssembly.

Unlike the other backends for Erlang and JavaScript, my work performs an additional step in between to eliminate all generic code from the AST.
To achieve this, I implemented _flow directed monomorphization_ as described in _"The simple essence of monomorphization"_ by Lutze et al.[^monomorphization] [^monomorphization-artifact]

## Demo

I also made an example project to showcase the supported features and to compare the performance between Gleam compiled to JavaScript and Gleam compiled to WebAssembly (spoiler: wasm wins 🚀).
It’s a raytracer running in the browser, rendering a three dimensional scene of spheres to a two dimensional HTML canvas (with some JS gluecode to set individual pixels).

You can [try it out here](https://tufteddeer.github.io/raytracing-gleam/).

The implementation is based on the series _"Ray Tracing in One Weekend"_.[^raytracing]
Like the compiler itself, building the demo was a really fun project.

When my compiler managed to compile most basic things like math, comparisons and `case`, I started implementing a ray tracer I compiled to JavaScript using regular Gleam.
I then tried to compile it using my own compiler and implemented (or repaired) more and more features as they where needed.

Having an application thats more close to real world programs definitely helped me to find some bugs that simply did not occured with the rather simple tests and benchmarks I did.

I think it's also a great showcase of what my compiler is able to do! We have got a working, non-trivial application rendering to an HTML canvas and it's faster than what the official Gleam compiler produces when targeting JavaScript!

## Features and limitations

It does not cover all Gleam features, but it's enough to do some useful things with it.
Some exciting stuff includes Gleam Externals to call foreign WebAssembly functions, tail recursion and generics (through monomorphization).

The implementation is kinda messy in some parts to be honest, but most of the time I was more focused on building a capable compiler than the quality of the implementation.
I should have done more research here and there to come up with cleaner solutions but I am still quite happy with what I achieved in relatively short time, especially since I don't had any prior experience in this kind of projects.


## Benchmarking

In this section, I present the results of the perfomance evaluation.
Keep in mind that I used Gleam 1.9 for this and generated JavaScript gained some performance in version 1.11. [^gleam1.11]

### Sieve of Eratosthenes

I compared the performance of the resulting binaries with the official Gleam/JavaScript compiler and the Gleam/WebAssembly compiler made by Danielle Maywood[^maywood].
All measurements where taken using Hyperfine (10 runs, 2 warmups), statistical analysis was done using Jamovi.[^jamovi]
Visualization is done with venz.dev.[^venz]

For fairness, I used the same implementation as Maywood.
Additionally, I implemented a tail-recursive implementation of the algorithm.
For brevity, I will not go into the results of the non-tail recursive version, but I want to mention that in my experiment JS was faster than both WebAssembly versions but slower than the tail recursive JS.

To allow the execution of WebAssembly modules that are not using tail recursion, the runtime was allowed more stack size.

The algorithm is calculating all prime numbers up to 30.000.


|   | Version                        | Mean (ms)        | Relative to #1    |
|---|-------------------------------|------------------|------------------|
| 1 | WebAssembly (optimized[^wasmopt])        | 55.7 ± 0.8       | 1.00             |
| 2 | WebAssembly                    | 56.3 ± 0.8       | 1.01 ± 0.02      |
| 3 | JavaScript (bundled & minified[^jsbundle]) | 75.9 ± 0.6       | 1.36 ± 0.02      |
| 4 | JavaScript                     | 87.4 ± 0.7       | 1.57 ± 0.02      |
| 5 | Maywood (optimized[^wasmopt])            | 2025.2 ± 36.9    | 36.33 ± 0.82     |
| 6 | Maywood                        | 2302.0 ± 202.7   | 41.30 ± 3.68     |


<figure>
    <img src="bench/sieve-tailrec.svg" alt="">
    <figcaption>Runtime <i>Sieve of Eratosthenes</i></figcaption>
</figure>

For a better y-scale, the results of the fastest four contendants:

<figure>
    <img src="bench/sieve-tailrec-fastest.svg" alt="">
    <figcaption>Runtime <i>Sieve of Eratosthenes</i></figcaption>
</figure>

<div class="card">
 <h4>tl;dr for the upcoming statistics babble: </h4>
 <hr>
 <p>
     Every version yields different results than the others, with one exception:
     Optimizing the WebAssembly binary generated with my compiler does not make a difference big enough that we can expect one binary to always outperform the other one!
 </p>
</div>


The data are not completely normally distributed (𝑝 < 0.001, 𝑊 = 0.585 for Maywoods WebAssembly).
Overall, the differences are significant (Kruskal–Wallis, 𝑋² = 56.1, 𝑝 ≤ 0.001, effect size 0.951), and the target platform or the backend used has an influence on runtime.
In the pairwise comparison, all pairs show 𝑝 = 0.002, 𝑊 = (−)5.35.

An exception is the artifact generated in the present work.
Optimization with wasm-opt has no statistically significant effect here (𝑝 = 0.506, 𝑊 = −2.46).

### Raytracer

#### Speed

Performance of the ray tracer was compared only to Gleam/JavaScript.
Execution was done manually in Chrome 139.0.7258.139 with 10 iterations and 2 warmups.

The rendered image is 400x255 pixels with 100 samples per pixel.

<figure>
    <img src="bench/raytracer.svg" alt="">
    <figcaption>Raytracer runtime</figcaption>
</figure>

Again, the WebAssembly version is faster than Gleam compiled to JavaScript (𝑝 < 0.001, 𝑊 = 5.35).
Like in the previous test, post-compilation optimization of the binary did not pose statistically significant effects (𝑝 = 0.033, 𝑊 = −3.85).

For this example, we can improve speed by compiling Gleam to WebAssembly by 90%!

#### Memory usage

Memory usage was measured using the _allocations on timeline_ tool in Chrome.

The numbers include the executed artifact (wasm/js files).

<figure>
    <img src="bench/raytracer_memory.svg" alt="">
    <figcaption>Raytracer memory usage</figcaption>
</figure>

#### Artifact size

<figure>
    <img src="bench/raytracer_size.svg" alt="">
    <figcaption>Raytracer artifact size (gzip)</figcaption>
</figure>

## Related work

The previously mentioned project by Danielle Maywood[^maywood]

## References


[^gleam1announcement]: [https://gleam.run/news/gleam-version-1/](https://gleam.run/news/gleam-version-1/)
[^monomorphization]: M. Lutze, P. Schuster, and J. I. Brachthäuser, „The Simple Essence of Monomorphization“, Proceedings of the ACM on Programming Languages, Bd. 9, Nr. OOPSLA1, S. 1015–1041, Apr. 2025, doi: 10.1145/3720472.
[^monomorphization-artifact]: M. Lutze, P. Schuster, and J. I. Brachthäuser, The Simple Essence of Monomorphization (Artifact). (2025). Association for Computing Machinery. Accessed: 18. Mai 2025. [Online]. Available: https://doi.org/10.5281/zenodo.14591555
[^raytracing]: Peter Shirley, Trevor David Black, and Steve Hollasch, Ray Tracing in One Weekend, 4.0.2 Aufl. 2025. Accessed: 9. August 2025. [Online]. Available: https://raytracing.github.io/books/RayTracingInOneW
eekend.html
[^gleam1.11]: [https://gleam.run/news/gleam-javascript-gets-30-percent-faster/](https://gleam.run/news/gleam-javascript-gets-30-percent-faster/)
[^maywood]: D. O. Maywood, „WebAssembly Target Implementation for Gleam“, 2024. Accessed May 23rd 2025. [Online] Available: https://daniellemaywood.uk/dissertation.pdf
[^jamovi]: The Jamovi Project, jamovi. (11. November 2024). Accessed: 2. August 2025. [Online]. Available: https://www.jamovi.org/
[^venz]: [https://try.venz.dev](https://try.venz.dev)
[^wasmopt]: ```wasm-opt --enable-reference-types --enable-tail-call --enable-gc -O2```

[^jsbundle]: ```esbuild --bundle <module>/gleam.main.mjs --minify --outdir=dist```