# Inside a CPU: an interactive 3D model

[Русская версия](README.ru.md)

A web page that shows how a processor is built and how it works with the rest of the computer. You can rotate, zoom and take the models apart in the browser, on desktop and on a phone. The page itself is in Russian.

**[Open the live version](https://megaknight777.github.io/hardware-3d/)**

![The CPU separates into layers, then is installed in its socket](docs/preview.gif)

## What it covers

- **The CPU on its own.** Lid, die, substrate and contacts layer by layer, then the die with its cores and cache, then a single core: decoder, registers, ALUs, FPU, L1 and L2.
- **Installation.** Empty socket, lowering the CPU, locking the frame and lever, fitting the cooler.
- **Data flow.** Eight steps from a mouse click to a frame on the screen, through SSD, RAM, cache, cores, GPU and monitor.
- **Intel and AMD.** A switch changes the model, the socket (LGA1700 or AM5), the die layout and the specs.
- **Diagrams below the model.** How Windows schedules tasks onto threads, how a core adds 5 + 3, and how much slower RAM and disks are than cache.

## Run it locally

No build step. Download the repository and open `index.html` in a browser.

## How it is made

- HTML, CSS and JavaScript with no framework, all in `index.html`
- [Three.js](https://threejs.org) 0.158, bundled in `lib`
- Every model is generated in code, with no imported 3D files
- Code and models were created with the help of AI (Claude)

## Accuracy

The models are simplified for teaching. The order of the blocks is close to the real chips, but sizes and contact counts are approximate. They are based on the Intel Core i9-14900K and AMD Ryzen 7 9700X. If you spot a mistake, please open an issue.

This project is not affiliated with Intel, AMD or Microsoft. Product names belong to their owners.

## License

[MIT](LICENSE). Three.js comes under its own MIT license: [lib/three-LICENSE.txt](lib/three-LICENSE.txt).
