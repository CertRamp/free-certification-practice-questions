# NVIDIA-Certified Associate: AI Infrastructure and Operations: free practice questions

15 original practice questions with answers and explanations. They are written against the official exam outline and are not taken from the real exam.

- Interactive version: https://certramplearning.com/practice-questions/nvidia-nca-aiio/
- Exam guide (format, domains, study plan): https://certramplearning.com/guides/nvidia-nca-aiio/

---

## Question 1

A manager asks why the team wants GPUs rather than more CPU servers for deep learning training. Which statement matches how NVIDIA's CUDA documentation describes the two architectures?

- **A.** GPUs have much higher single-thread performance than CPUs, so each individual operation finishes sooner
- **B.** A GPU runs thousands of threads in parallel, trading single-thread speed for much greater total throughput
- **C.** CPUs cannot perform the floating-point matrix operations that neural networks need
- **D.** GPUs dedicate more transistors to data caching and flow control, which is why they hide memory latency so well

<details>
<summary>Show answer</summary>

**Answer: B.** CPUs are designed for low latency on a serial sequence of operations and run a few tens of threads in parallel. GPUs devote more transistors to data processing and run thousands of threads at once, which suits the highly parallel arithmetic of deep learning.

- A: The opposite is true: a GPU accepts lower single-thread performance in exchange for higher total throughput.
- B: Correct. The CUDA guide describes the CPU as optimised to run a serial thread as fast as possible and the GPU as optimised for thousands of parallel threads and much greater total throughput.
- C: CPUs can perform these operations; they simply run far fewer of them in parallel.
- D: Dedicating more transistors to caching and flow control is how the CUDA guide characterises CPUs, not GPUs.

</details>

## Question 2

Which statement best contrasts the infrastructure considerations for training a large model with those for serving it in production?

- **A.** Inference always needs more total compute than training because the model runs continuously
- **B.** Training is mainly judged on per-user response time, while inference runs as an offline batch process
- **C.** Inference runs only on CPUs, so GPU capacity is needed for training alone
- **D.** Training is very compute-intensive; inference balances per-user responsiveness with serving many users

<details>
<summary>Show answer</summary>

**Answer: D.** Training sizing is driven by total compute, data and time to train. Inference sizing is driven by service levels: latency for each request and throughput across concurrent users, which is why inference has its own optimisation techniques.

- A: Training a large model is the heavier workload; NVIDIA cites around 3.8 x 10^25 operations to train Llama 3.1 405B. Inference demand varies with usage.
- B: This reverses the two. Responsiveness to each user is an inference concern; training is a long-running compute job.
- C: Inference is commonly GPU-accelerated, especially for large language models.
- D: Correct. NVIDIA describes training as enormously compute-hungry and inference as a trade-off between per-user latency and serving many users at once.

</details>

## Question 3

An LLM serving team sees that the first phase of each request, where all input tokens are processed together, is compute-heavy, while the token-by-token generation that follows behaves differently. Which serving approach runs these two phases on separate GPUs?

- **A.** Disaggregated serving, which places the prefill and decode phases on different GPUs
- **B.** Speculative decoding, where a smaller model drafts tokens for a larger model to check
- **C.** Data-parallel training across several nodes
- **D.** Multi-Instance GPU partitioning of a single GPU

<details>
<summary>Show answer</summary>

**Answer: A.** Prefill processes the whole prompt at once and is computationally heavy; decode generates one token at a time. Because the phases stress hardware differently, disaggregated serving gives prefill its own set of GPUs, separate from the GPUs that run decode.

- A: Correct. NVIDIA describes disaggregated serving as using separate GPUs for the prefill and decode phases of inference.
- B: Speculative decoding reduces waiting time during generation, but it does not split prefill and decode across GPUs.
- C: Data parallelism is a training technique for spreading batches over GPUs; it is not an inference serving pattern for request phases.
- D: MIG splits one GPU into isolated instances, but it does not by itself assign the prefill and decode phases to different hardware.

</details>

## Question 4

A platform team wants a trusted source for GPU-optimised framework containers, pretrained models and Kubernetes Helm charts. Which part of the NVIDIA software stack provides this?

- **A.** Slurm, the workload manager that queues, schedules and launches multi-node batch jobs
- **B.** The baseboard management controller (BMC) built into each DGX system
- **C.** The NGC catalog of GPU-optimised containers, pretrained models and Helm charts
- **D.** The NVIDIA License System that serves licenses to vGPU client VMs

<details>
<summary>Show answer</summary>

**Answer: C.** NGC containers bundle frameworks, libraries and dependencies so they run consistently from cloud to data centre to edge. Pretrained models can be used for inference or fine-tuning, and Helm charts help deploy GPU-optimised applications on Kubernetes.

- A: Slurm is a workload manager for scheduling jobs; it does not distribute containers or models.
- B: The BMC is for out-of-band hardware management, not for publishing software.
- C: Correct. NVIDIA describes the NGC catalog as curated GPU-optimised software for AI, HPC and visualisation, with every image security scanned and performance tested on GPUs.
- D: The NVIDIA License System licenses vGPU software; it is not a software catalogue.

</details>

## Question 5

A company has trained models in PyTorch, exported others to ONNX and optimised some with TensorRT. It wants one inference server that exposes HTTP/REST and gRPC endpoints, batches requests dynamically and reports latency and GPU utilisation metrics. Which NVIDIA component fits?

- **A.** NVIDIA Data Center GPU Manager (DCGM)
- **B.** NVIDIA Unified Fabric Manager (UFM)
- **C.** NVIDIA Triton Inference Server
- **D.** NVIDIA Base Command Manager

<details>
<summary>Show answer</summary>

**Answer: C.** In the deployment stage of the AI life cycle, an inference server turns trained models into network services. Triton's multi-framework backends, dynamic batching and built-in metrics make it NVIDIA's general-purpose answer for that stage.

- A: DCGM monitors and diagnoses GPUs; it does not serve models.
- B: UFM manages InfiniBand fabrics and their telemetry, not inference.
- C: Correct. Triton deploys models from TensorRT, PyTorch, ONNX and other frameworks, supports dynamic batching and concurrent model execution, and exposes HTTP/REST and gRPC protocols with metrics.
- D: Base Command Manager provisions and administers clusters; it is not a model server.

</details>

## Question 6

In NVIDIA's DGX SuperPOD reference architecture, which component is described as a software suite that gives developers AI tools and frameworks and gives IT teams orchestration and management tools?

- **A.** NVIDIA AI Enterprise
- **B.** NVIDIA Unified Fabric Manager
- **C.** Slurm
- **D.** NVIDIA Base Command Manager

<details>
<summary>Show answer</summary>

**Answer: A.** A SuperPOD combines several NVIDIA solutions with distinct jobs: Base Command Manager runs the cluster, UFM runs the fabric, Slurm schedules jobs and NVIDIA AI Enterprise supplies the AI software. Knowing which product does what is a recurring theme of this objective.

- A: Correct. The reference architecture describes NVIDIA AI Enterprise as a suite of AI development tools and frameworks plus orchestration and management tools for IT.
- B: UFM manages the InfiniBand compute and storage fabrics with real-time telemetry; it is not a developer software suite.
- C: Slurm is the workload scheduler for multi-node batch jobs, not a suite of AI frameworks.
- D: Base Command Manager is the cluster management solution for provisioning and administration, not the AI framework suite.

</details>

## Question 7

An architect proposes adding NVIDIA BlueField DPUs to GPU servers. What is the main benefit she is after?

- **A.** Additional Tensor Cores on the server that speed up model training and fine-tuning
- **B.** Replacing the GPUs for inference workloads at a lower cost per served request
- **C.** High-bandwidth GPU-to-GPU links between the GPUs inside a single server
- **D.** Offloading networking, storage, security and management work from the host CPU

<details>
<summary>Show answer</summary>

**Answer: D.** Moving infrastructure services onto the DPU frees host CPU cycles for applications and separates infrastructure from business workloads, which supports a zero-trust design. BlueField is programmable through the NVIDIA DOCA framework.

- A: A DPU does not add GPU compute; training throughput still comes from the GPUs.
- B: A DPU is an infrastructure processor, not a substitute for GPUs running models.
- C: GPU-to-GPU connectivity inside a DGX system comes from NVLink and NVSwitch, not a DPU.
- D: Correct. NVIDIA describes BlueField-3 as offloading, accelerating and isolating software-defined networking, storage, security and management, running its own software on Arm cores.

</details>

## Question 8

In a multi-node training job, profiling shows that gradients are copied from GPU memory into host memory before the network adapter sends them. Which NVIDIA technology provides a direct data path between the GPU and the network adapter?

- **A.** Multi-Instance GPU (MIG)
- **B.** GPUDirect RDMA
- **C.** Time-sliced vGPU
- **D.** NVLink between the GPUs inside the server

<details>
<summary>Show answer</summary>

**Answer: B.** Avoiding the copy to host memory reduces latency and CPU overhead for inter-node communication. Distributed training depends heavily on this kind of fast GPU-to-network path in addition to a high-bandwidth fabric.

- A: MIG partitions a GPU into isolated instances; it does not change how data moves to the network adapter.
- B: Correct. GPUDirect RDMA enables a direct path for data exchange between the GPU and a third-party peer device such as a network interface, using standard PCI Express features.
- C: Time-sliced vGPU shares a GPU between virtual machines; it is unrelated to the network data path.
- D: NVLink connects GPUs to each other within a system; it does not give the network adapter direct access to GPU memory.

</details>

## Question 9

In the DGX SuperPOD reference architecture for DGX H100, which network carries the GPU traffic between nodes during a multi-node training job?

- **A.** The rail-aligned InfiniBand compute fabric
- **B.** The in-band management Ethernet network
- **C.** The out-of-band management Ethernet network
- **D.** NVLink and NVSwitch inside each DGX system

<details>
<summary>Show answer</summary>

**Answer: A.** A SuperPOD separates traffic into a compute fabric, a storage fabric, an in-band management network and an out-of-band management network. Inside a node, GPUs talk over NVLink; between nodes, they talk over the InfiniBand compute fabric.

- A: Correct. The compute fabric connects the GPU nodes over InfiniBand; traffic between nodes or between rails traverses the spine layer.
- B: The in-band Ethernet network serves cluster management services, home file systems and access to external services such as the NGC registry.
- C: The out-of-band network connects management ports of systems, switches and PDUs; it does not carry workload traffic.
- D: NVLink and NVSwitch connect the eight GPUs within one DGX H100. Traffic between nodes needs the compute fabric.

</details>

## Question 10

A cluster design needs a network that connects the management ports of the DGX systems, management servers, storage, network switches and rack PDUs. Which SuperPOD network serves this role?

- **A.** The compute fabric
- **B.** The storage fabric
- **C.** The in-band management network
- **D.** The out-of-band management network

<details>
<summary>Show answer</summary>

**Answer: D.** Keeping device management on a separate out-of-band network means administrators can still reach hardware when the data networks or operating systems are down. It is a standard building block of an accelerated cluster.

- A: The compute fabric carries GPU traffic between nodes, not device management ports.
- B: The storage fabric carries storage I/O to the high-performance file system.
- C: The in-band network carries management services and user-facing access such as home directories and NGC; it is not the network for device management ports.
- D: Correct. The reference architecture's out-of-band Ethernet fabric connects the management ports of DGX systems, management servers, storage, networking gear and rack PDUs.

</details>

## Question 11

Several small inference services each use only a fraction of an H100 GPU. The owners need predictable latency and want a fault in one service not to affect the others. What is the most suitable approach?

- **A.** Give each service its own full GPU so that nothing is shared
- **B.** Run all services as ordinary processes on one GPU without partitioning
- **C.** Partition the GPU into isolated Multi-Instance GPU (MIG) instances
- **D.** Add a BlueField DPU to the server

<details>
<summary>Show answer</summary>

**Answer: C.** MIG assigns L2 cache banks, memory controllers and SMs to each instance, so one tenant cannot affect another's throughput or scheduling. That makes it a good way to scale right-sized GPU capacity for many small workloads.

- A: This isolates the services but leaves most of each GPU idle, which is the utilisation problem MIG is designed to solve.
- B: Unpartitioned sharing lets one workload thrash caches or saturate memory bandwidth for the others, so latency is not predictable.
- C: Correct. MIG splits supported GPUs into up to seven instances with separate paths through the memory system, a defined quality of service and fault isolation.
- D: A DPU offloads infrastructure functions; it does not partition GPU compute or memory between workloads.

</details>

## Question 12

The DGX H100 user guide lists six 3.3 kW power supplies in a 4+2 redundant configuration. What does the 4+2 configuration mean?

- **A.** All six supplies must be installed and working before the system is able to power on
- **B.** Four supplies carry the load and up to two can fail without stopping the system
- **C.** The complete system draws at most 3.3 kW at full load
- **D.** Four supplies power the GPUs and two supplies power the CPUs and motherboard

<details>
<summary>Show answer</summary>

**Answer: B.** Power redundancy notation tells facility planners how many supplies are needed and how many can fail. With the DGX H100 user guide listing a maximum of 10.2 kW for a single system, rack power and cooling must be planned for far higher density than typical CPU servers.

- A: A redundant configuration exists precisely so that the system does not depend on every supply.
- B: Correct. In a 4+2 design four supplies are sufficient for operation and the remaining two provide redundancy.
- C: 3.3 kW is the rating of each supply; the system is specified for considerably more, up to 10.2 kW.
- D: The notation describes redundancy, not a split of supplies between components.

</details>

## Question 13

After a GPU board is replaced, an administrator wants the most thorough DCGM diagnostic, including memory, PCIe/NVLink and stress tests, before returning the node to production. Which command fits?

- **A.** dcgmi diag -r 1
- **B.** dcgmi health -c
- **C.** dcgmi diag -r 2
- **D.** dcgmi diag -r 3

<details>
<summary>Show answer</summary>

**Answer: D.** DCGM separates passive health monitoring, which runs alongside jobs, from active diagnostics, which need the GPU to themselves. Deeper diagnostic levels take longer and are the right choice after hardware changes.

- A: Level 1 is a quick check that runs in seconds; it does not include stress testing.
- B: This reports the status of the background health watches. It is non-invasive and does not run active stress tests.
- C: Level 2 is a medium run of about two minutes; it is less thorough than level 3.
- D: Correct. Level 3 is the long diagnostic of about 15 minutes and includes memory, PCIe/NVLink and stress tests.

</details>

## Question 14

A Kubernetes team wants to automate installing and managing the NVIDIA driver, the container toolkit, the Kubernetes device plugin, GPU Feature Discovery and DCGM-based monitoring on every GPU node. What should it deploy?

- **A.** The NVIDIA GPU Operator
- **B.** Slurm
- **C.** NVIDIA Unified Fabric Manager
- **D.** The NVIDIA Virtual GPU Manager

<details>
<summary>Show answer</summary>

**Answer: A.** Without the operator, each GPU node needs drivers, runtime, device plugin and monitoring installed and kept in step by hand. The GPU Operator handles that life cycle so Kubernetes can schedule GPU workloads reliably.

- A: Correct. The GPU Operator uses the Kubernetes operator framework to automate the management of all NVIDIA software components needed to provision GPUs.
- B: Slurm schedules batch jobs; it does not install and manage NVIDIA software on Kubernetes nodes.
- C: UFM manages InfiniBand fabrics, not GPU node software in Kubernetes.
- D: The Virtual GPU Manager runs in a hypervisor to share GPUs between virtual machines; it does not manage Kubernetes node components.

</details>

## Question 15

A virtual machine running a large training job must have exclusive use of an entire physical GPU, with no sharing with other VMs. Which virtualization option fits?

- **A.** A time-sliced vGPU
- **B.** A MIG-backed vGPU
- **C.** GPU passthrough
- **D.** Installing the NVIDIA License System client in the VM

<details>
<summary>Show answer</summary>

**Answer: C.** NVIDIA vGPU lets multiple VMs share a GPU, either time-sliced or backed by MIG instances. Passthrough is the choice when one VM needs the whole GPU and sharing is not wanted.

- A: Time-sliced vGPU lets several VMs share one physical GPU, which is not exclusive use.
- B: A MIG-backed vGPU maps to one GPU instance, a partition of the physical GPU, rather than the whole device.
- C: Correct. With passthrough the entire physical GPU is assigned to one VM, bypassing the NVIDIA Virtual GPU Manager, and is used only by that VM's driver.
- D: Licensing is a separate requirement for vGPU software; it does not decide how the GPU is allocated.

</details>

