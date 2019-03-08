### 使用Athena++并行仿真

现在让我们进行更实际的模拟。为了运行更大规模的仿真，需要并行化。Athena++提供两种方式并行化：基于OpenMP的共享内存并行化和基于MPI的分布式内存并行化。也可以结合二者实现混合并行化。在本章中，您将学习如何运行并行仿真。我们没有介绍如何为并行仿真配置环境；请咨询您的系统管理员。

### MPI并行化

OpenMP并行化是共享内存并行化，通常只在一个计算节点内工作。对于更大的模拟，需要分布式内存并行化。消息传递接口（MPI）正是对应的标准。要使用MPI，您需要在系统上安装MPI。大多数的大学集群系统或超级计算机应该都拥有它，但有时你需要加载模块。请参阅系统文档。MPI的安装不在本教程范围内。

MPI有很多变体，但大多数都可以使用。这里我们假设MPI C++编译器的名称是`mpicxx`，但请相应地替换它。

这里我们还解释了如何使用HDF5输出，这对于并行仿真非常方便。

1a\. 使用`-mpi`选项配置和编译代码
```shell
> cd ~/athena
> python configure.py --prob blast -b --flux hlld -mpi
Your Athena++ distribution has now been configured with the following options:
  Problem generator:       blast
  Coordinate system:       cartesian
  Equation of state:       adiabatic
  Riemann solver:          hlld
  Reconstruction method:   plm
  Hydro integrator:        vl2
  Magnetic fields:         ON
  Special relativity:      OFF
  General relativity:      OFF
  Frame transformations:   OFF
  Viscosity:               OFF
  Compiler and flags:      mpicxx  -O3
  Debug flags:             OFF
  Linker flags:              -lhdf5
  MPI parallelism:         ON
  OpenMP parallelism:      OFF
  HDF5 Output:             ON
> make clean
> make
```
1b\. 使用MPI和HDF5配置和编译代码（可选但是推荐）

如果您的系统上安装了HDF5库（并行版本通常称为pHDF5），则可以使用HDF5输出。要启用此功能，请使用`-hdf5`选项配置代码。该代码假定库名称为`libhdf5`。 如果不是，则需要编辑Makefile文件（请参阅[[编译]]）。
```shell
> python configure.py --prob blast -b --flux hlld -mpi -hdf5
> make clean
> make
```

2\. 编辑输入文件以设置域分解。让我们以三维MHD爆炸波测试为例。首先，注释掉`num_threads`参数（这不是必需的，只是为了避免混淆）。
```xml
<mesh>
...
#num_threads = 4         # Number of OpenMP threads per process
```

然后指定分解单元的大小`MeshBlock`，根网格大小为：
```xml
<mesh>
nx1        = 64         # Number of zones in X1-direction
nx2        = 64         # Number of zones in X2-direction
nx3        = 64         # Number of zones in X3-direction
```

要将该区域剖分为32<sup>3</sup>的单元块，请在输入文件中的`<mesh>`块之后（实际上任何位置都可以）添加以下输出块：
```xml
<meshblock>
nx1        = 32         # Number of zones per MeshBlock in X1-direction
nx2        = 32         # Number of zones per MeshBlock in X2-direction
nx3        = 32         # Number of zones per MeshBlock in X3-direction
```

这产生了总共包含2×2×2=8个MeshBlock的网格。显然，根网格必须可以被MeshBlock的大小整除。每个MPI进程都可以在一个或多个MeshBlock上工作，并且每个进程的MeshBlock数量不一定相等，尽管建议相等。因此，在此配置中，您最多可以使用8个进程。如果要运行更大规模的仿真，可以增加根网格大小。例如，如果要将分辨率加倍并使用64个进程，可以按如下方式修改输入文件：
```xml
<mesh>
nx1        = 128        # Number of zones in X1-direction
nx2        = 128        # Number of zones in X2-direction
nx3        = 128        # Number of zones in X3-direction

<meshblock>
nx1        = 32         # Number of zones per MeshBlock in X1-direction
nx2        = 32         # Number of zones per MeshBlock in X2-direction
nx3        = 32         # Number of zones per MeshBlock in X3-direction
```

由于这是教程的一部分，我们希望快速获得结果，所以这里使用的问题规模相对较小。为了获得更好的性能，建议使用更大的MeshBlock。对于具有高级矢量指令（AVX）SIMD支持的特殊英特尔处理器（如2.5GHz Haswell Xeon），建议每个内核（进程或线程）大约643个单元，但最佳块大小取决于问题和计算机（以及您的容差）。高效地使用代码和计算机是用户的责任！

（可选）如果使用HDF5选项配置代码，请将输出格式更改为HDF5。
```xml
<output1>
file_type  = hdf5       # HDF5 data dump
variable   = prim       # variables to be output
dt         = 0.1        # time increment between outputs
```

3\. 使用MPI运行代码

如何启动MPI程序取决于系统，因此请参阅系统的文档。在计算机集群和超级计算机上，通常使用诸如PBS和Slurm之类的作业调度软件，且需要一个作业脚本来提交作业。请注意，我们没有足够的人力为特定机器上的问题提供支持。要启动MPI程序，通常使用`mpiexec`命令。根据系统的不同，它可能是`mpirun`，`aprun`等。为了使用8个核启动并行仿真，请使用
```shell
> mpiexec -n 8 ~/athena/bin/athena -i athinput.blast > log
```

标准输出被重定向到名为“log”的文件。

4\. 链接VTK文件（用于VTK输出）

指定VTK输出时，每次输出都会为各个MeshBlock创建文件。为方便起见，`vis/vtk`目录中提供了`join_vtk++`程序。该程序将VTK文件组合成一个大的VTK文件。你可以按如下方式编译它
```shell
> gcc -o join_vtk++ join_vtk++.cpp -lm
```

按如下方式使用它
```shell
> join_vtk++ -o Blast.00000.vtk Blast.block0.out1.00000.vtk Blast.block1.out1.00000.vtk ...
```

5\. 可视化在最后一节进行说明

### OpenMP并行化

OpenMP是基于指令的并行化，它可以在计算节点内并行化。许多编译器都支持它，无需另外安装软件。让我们像上一节一样模拟三维MHD爆炸波。

1\. 使用`-omp`选项配置与编译代码
```shell
> cd ~/athena
> python configure.py --prob blast -b --flux hlld -omp
Your Athena++ distribution has now been configured with the following options:
  Problem generator:       blast
  Coordinate system:       cartesian
  Equation of state:       adiabatic
  Riemann solver:          hlld
  Reconstruction method:   plm
  Hydro integrator:        vl2
  Magnetic fields:         ON
  Special relativity:      OFF
  General relativity:      OFF
  Frame transformations:   OFF
  Viscosity:               OFF
  Compiler and flags:      g++  -O3 -fopenmp
  Debug flags:             OFF
  Linker flags:
  MPI parallelism:         OFF
  OpenMP parallelism:      ON
  HDF5 Output:             OFF
```

2\. 移动到工作目录并复制示例输入文件
```shell
> cd ~/work
> cp ~/athena/inputs/mhd/athinput.blast .
```

3\. 编辑输入文件来设置域分割和每个进程的OpenMP线程数

我们对采用与MPI案例相同的域分解方式进行OpenMP并行化。您必须将计算域分解成名为MeshBlocks的较小单元。
```xml
<mesh>
nx1        = 64         # Number of zones in X1-direction
...
nx2        = 64         # Number of zones in X2-direction
...
nx3        = 64         # Number of zones in X3-direction
...
num_threads = 4         # Number of OpenMP threads per process

<meshblock>
nx1        = 64         # Number of zones in X1-direction per MeshBlock
nx2        = 32         # Number of zones in X2-direction per MeshBlock
nx3        = 32         # Number of zones in X3-direction per MeshBlock
```

在此示例中，根网格大小为64<sup>3<\sup>，可以创建4个包含64x32x32单元的MeshBlock。另外，此示例还需要指定启动4个线程。请注意，MeshBlock的数量必须大于或等于线程数。OpenMP并行化的最佳线程数取决于系统和问题的规模。请注意，此输入文件中的问题规模相对较小。

4\. 实际运行仿真
```shell
> ~/athena/bin/athena -i athinput.blast
```

5\. 可视化结果

本次运行中，代码为每个MeshBlock的每个输出时间步创建一个VTK文件。您可以使用HDF5输出将数据组合到单个文件中。3D数据的可视化与MPI案例相同，在本页末尾进行了说明。

6\. 改变线程数比较性能

在模拟结束时，代码将显示运行的时间和性能。
```shell
cpu time used  = 2.86014892578125e+02
zone-cycles/cpu_second = 2.97875406250000e+05

omp wtime used = 7.46549757500034e+01
zone-cycles/omp_wsecond = 1.14120725000000e+06
```

“omp wtime”是实际的挂钟时间，“cpu time”时间是总CPU时间。 因此，二者之比是OpenMP并行化实现的加速。您需要比较这些数字并进行调整以获得最佳结果。再次强调，每个进程应该使用多少个线程（MPI rank）取决于系统。我们稍后会再次讨论这个问题。

### 混合仿真（高级用户）

