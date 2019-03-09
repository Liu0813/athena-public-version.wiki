### 静态网格细化

静态网格细化意味着计算域的某些区域被更精细的网格覆盖，但它们是固定的而不是自适应的。这不像AMR那样灵活，但它比AMR更快（并且更容易分析），并且在天体物理学中的问题中通常很有用。如果事先知道感兴趣的区域，我们建议使用SMR而不是AMR。有关网格结构的详细信息，请参阅[[静态网格细化]]。

让我们再次回到笛卡尔坐标系中的爆炸波测试，并且提出我们想要解决爆炸中心附近的区域（注意：这只是一个例子而不是出于物理驱动——你可能想要求解冲击波波前。对于这样的应用请参阅下面的AMR程序）。

首先，由于SMR涉及复杂的网格结构，强烈建议使用HDF5输出。要使用HDF5配置代码：
```shell
> python configure.py --prob blast --flux hlld -b -hdf5
```

该配置包括磁场。要启用MPI并行化，只需添加`-mpi`选项。请注意，SMR和AMR不需要其他选项。

让我们在发生爆炸的中心附近放置网格。首先，您必须在输入文件中将`<mesh>`细化标志设置为`static`。然后必须将计算域分解为更小的MeshBlock，因为MeshBlock是细化的单元。由于较小的MeshBlocks更灵活但计算效率低，因此必须仔细设置Meshblocks的大小。以下示例生成包含64<sup>3</sup>个单元格的根网格和包含16<sup>3</sup>个单元格的MeshBlocks：
```xml
...
<mesh>
nx1        = 64         # Number of zones in X1-direction
x1min      = -1.0       # minimum value of X1
x1max      =  1.0       # maximum value of X1
ix1_bc     = periodic   # inner-X1 boundary flag
ox1_bc     = periodic   # outer-X1 boundary flag

nx2        = 64         # Number of zones in X2-direction
x2min      = -1.0       # minimum value of X2
x2max      =  1.0       # maximum value of X2
ix2_bc     = periodic   # inner-X2 boundary flag
ox2_bc     = periodic   # outer-X2 boundary flag

nx3        = 64         # Number of zones in X3-direction
x3min      = -1.0       # minimum value of X3
x3max      =  1.0       # maximum value of X3
ix3_bc     = periodic   # inner-X3 boundary flag
ox3_bc     = periodic   # outer-X3 boundary flag

num_threads = 1         # Number of OpenMP threads per process
refinement = static

<meshblock>
nx1    =  16
nx2    =  16
nx3    =  16
...
```

然后我们必须指定要细化的区域。要在中心附近获得双倍分辨率，请添加以下块：
```xml
<refinement1>
x1min=-0.5
x1max= 0.5
x2min=-0.5
x2max= 0.5
x3min=-0.5
x3max= 0.5
level=1
```

您可以添加更多块，例如`refinement2`，`refinement3`，...，细化区域可以相互重叠——代码生成满足所有条件的最小细化网格。如果您想获得更高的分辨率，只需设置更高的`level`即可。

在实际运行模拟之前，强烈建议通过使用`-m`选项运行代码来检查网格结构。
```shell
> ~/athena/bin/athena -i athinput.example -m 1
Root grid = 4 x 4 x 4 MeshBlocks
Total number of MeshBlocks = 120
Number of physical refinement levels = 1
Number of logical  refinement levels = 3
  Physical level = 0 (logical level = 2): 56 MeshBlocks, cost = 56
  Physical level = 1 (logical level = 3): 64 MeshBlocks, cost = 64
Number of parallel ranks = 1
  Rank = 0: 120 MeshBlocks, cost = 120
Load Balancing:
  Minimum cost = 1, Maximum cost = 1, Average cost = 1

See the 'mesh_structure.dat' file for a complete list of MeshBlocks.
Use 'python ../vis/python/plot_mesh.py' or gnuplot to visualize the mesh structure.
```

这将输出网格创建的统计信息，如果您指定了要使用的进程数（在`-m 1`中替换`1`），则会输出负载平衡相关信息。此选项还会生成“mesh_structure.dat”，可以使用gnuplot读取。
```shell
> gnuplot
> splot "mesh_structure.dat" w l
```

![网格结构](images/mesh_structure.png)

请注意，尽管在根级别上有4<sup>3</sup>个MeshBlocks，在细化级别上有4<sup>3</sup>个MeshBlocks，但MeshBlocks的总数实际上是120。这是因为Athena++不会求解重叠的MeshBlocks，而是将一个粗糙的MeshBlock替换为8（在3D中，4在2D）个精细的MeshBlocks。这通常会导致一个奇怪的数字（不是2的幂）MeshBlocks，但你不必担心它——它不浪费计算资源，实际上是在节省。您只需为并行计算分配合理数量的进程。

如果网格结构看起来像预期的那样，您可以像往常一样运行它并可视化数据。

您可以使用VisIt上的“网格”图来可视化网格结构。然而，这个情况下绘图可能太拥挤，因为它画出了所有单元。 “IndexSelect”操作控件可用于提取MeshBlocks之间的边界。

![IndexSelect1](images/indexselect1.png)

您可以通过设置`Incr I=nx1`，J=nx2，K=nx3`来提取MeshBlocks的边框（曲面）。

![IndexSelect2](images/indexselect2.png)

![使用SMR的爆炸波](images/smrblast.png)

### 自适应网格细化

本教程中涉及的最后一个主题是自适应网格细化。通过此功能，代码可以根据用户定义的细化条件函数自适应地创建和销毁更精细的MeshBlock。有关详细信息，请参阅[[自适应网格细化]]。在这里，我们演示如何实现细化条件并运行AMR计算。