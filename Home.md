Welcome to the deepwise documentation.
deepwise is a lightweight neural network library written in Rust and exposed to Python via PyO3.
It is designed for flexibility, performance, and ease of integration – you can build, train, and customize your networks with full control over the forward pass and training loop.

deepwise provides you:

- **Modular layers**: ``Linear`` layers with configurable activations and per‑neuron freezing.
- **Custom training loops**: you are not locked into a single ``fit()`` method; you can write your own forward/backward/update steps.
- **Subclassable Network**: override ``forward()`` to implement arbitrary architectures (e.g., residual connections, multi‑output).
- **Built‑in normalizers**: ``Normalizer`` (with X and y scaling) and ``SimpleNormalizer`` (X only).
- **Optimizers**: SGD and Adam, usable both inside the ``fit()`` method or manually per‑neuron.
- **Serialisation**: planned ``save``/``load`` functions.

The library is ideal when you need fine‑grained control over training, freezing, gradient accumulation, or forward pass logic.