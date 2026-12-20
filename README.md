# Franco H. Robotti

**Less compute for locomotion. More room for onboard intelligence.**

I’m an independent researcher and developer in Córdoba, Argentina. I created [**MiniFANM**](https://github.com/FrancoHRobotti/MiniFANM), a compact neural locomotion controller for robotic edge computing. I use reinforcement learning and simulation to study how controller design affects the time and compute a robot needs to choose its next action.

## Featured: MiniFANM on Unitree Go2

<p>
<a href="https://youtu.be/23-wKQJ239I"><img src="https://raw.githubusercontent.com/FrancoHRobotti/MiniFANM/main/minifanm-go2-flat-oblique.jpg" alt="Unitree Go2 Flat: MiniFANM and reference controller" width="49%"></a>
<a href="https://youtu.be/23-wKQJ239I"><img src="https://raw.githubusercontent.com/FrancoHRobotti/MiniFANM/main/minifanm-go2-rough-stairs-support.jpg" alt="Unitree Go2 Rough: MiniFANM on uneven terrain" width="49%"></a>
</p>

[Go2 Flat & Rough demo](https://youtu.be/23-wKQJ239I) · [Latency demo](https://youtu.be/xBeVqngizxE) · [Foot-slip demo](https://youtu.be/OYMWg8dg4is)

In MuJoCo simulation, MiniFANM used **88.35% fewer actor parameters on Flat** and **84.59% fewer on Rough** than the reference MLP. On Go2 Flat, median inference latency was **76.53% lower** on an NVIDIA T4, including CPU → GPU → CPU.

[Benchmarks and test conditions](https://github.com/FrancoHRobotti/MiniFANM) · [LinkedIn](https://www.linkedin.com/in/franco-h-robotti-44662b386/) · [X](https://x.com/FRANHR14)

MiniFANM is available for integration and licensing.

*Space for Intelligence, Freedom for Innovation.*
