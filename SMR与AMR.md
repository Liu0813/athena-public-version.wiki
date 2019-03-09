### 静态网格细化

静态网格细化意味着计算域的某些区域被更精细的网格覆盖，但它们是固定的而不是自适应的。这不像AMR那样灵活，但它比AMR更快（并且更容易分析），并且在天体物理学中的问题中通常很有用。如果事先知道感兴趣的区域，我们建议使用SMR而不是AMR。有关网格结构的详细信息，请参阅[[静态网格细化]]。

让我们再次回到[[笛卡尔坐标系中的爆炸波测试|使用OpenMP和MPI运行三维MHD]]，并且提出我们想要解决爆炸中心附近的区域（注意：这只是一个例子而不是出于物理驱动——你可能想要求解冲击波波前。对于这样的应用请参阅下面的AMR程序）。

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

细化条件可以是任意的。例如，密度或压力梯度（或曲率）通常用于检测诸如冲击之类的不连续性。对于恒星形成计算，Jeans条件是一种标准技术，用于生成更精细的网格来以一定数量的单元求解局部Jeans长度。为了解决爆炸波测试中的冲击波前沿，让我们在`src/pgen/blast.cpp`中添加以下代码：
```C++
int RefinementCondition(MeshBlock *pmb);

void Mesh::InitUserMeshData(ParameterInput *pin)
{
  if(adaptive==true)
    EnrollUserRefinementCondition(RefinementCondition);

  return;
}

// refinement condition: density and pressure curvature
int RefinementCondition(MeshBlock *pmb)
{
  AthenaArray<Real> &w = pmb->phydro->w;
  Real maxeps=0.0;
  for(int k=pmb->ks; k<=pmb->ke; k++) {
    for(int j=pmb->js; j<=pmb->je; j++) {
      for(int i=pmb->is; i<=pmb->ie; i++) {
        Real epsr= (std::abs(w(IDN,k,j,i+1)-2.0*w(IDN,k,j,i)+w(IDN,k,j,i-1))
                   +std::abs(w(IDN,k,j+1,i)-2.0*w(IDN,k,j,i)+w(IDN,k,j-1,i))
                   +std::abs(w(IDN,k+1,j,i)-2.0*w(IDN,k,j,i)+w(IDN,k-1,j,i)))/w(IDN,k,j,i);
        Real epsp= (std::abs(w(IPR,k,j,i+1)-2.0*w(IPR,k,j,i)+w(IPR,k,j,i-1))
                   +std::abs(w(IPR,k,j+1,i)-2.0*w(IPR,k,j,i)+w(IPR,k,j-1,i))
                   +std::abs(w(IPR,k+1,j,i)-2.0*w(IPR,k,j,i)+w(IPR,k-1,j,i)))/w(IPR,k,j,i);
        Real eps = std::max(epsr, epsp);
        maxeps = std::max(maxeps, eps);
      }
    }
  }
  // refine : curvature > 0.01
  if(maxeps > 0.01) return 1;
  // derefinement: curvature < 0.005
  if(maxeps < 0.005) return -1;
  // otherwise, stay
  return 0;
}
```

这是用于双马赫反射测试（`src/pgen/dmr.cpp`）的准则的三维版本。当需要细化MeshBlock时，此函数返回1。如果可以取消细化此MeshBlock，则返回-1，否则返回0。使用`Mesh::EnrollUserRefinementCondition()`函数来设置此`RefinementCondition()`函数。然后重建代码，并通过修改输入文件设置`mesh/refinement=adaptive`来激活AMR，如下所示：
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
refinement  = adaptive  # Adaptive Mesh Refinement
numlevel    = 3         # Number of AMR levels
derefine_count = 5      # Number of Steps

<meshblock>
nx1 = 8
nx2 = 8
nx3 = 8

# remove the <refinement1> block as it is not needed any more
# if the block is still present, the solver will apply this SMR 
# and refine further if prompted by the AMR refinement condition
...
```

细化标志设置为自适应，`numlevel`为3，这意味着可以生成最多三个（包括根级别）精细级别。换句话说，最大分辨率比根级别更细化了2<sup>2</sup>=4倍。`derefine_count`参数意味着至少`derefine_count`时间步长（在这种情况下为5个时间步）内不会去除新创建的MeshBlock。这抑制了MeshBlocks不必要的创建和销毁。

为了增加灵活性，我们在这里使用包含8<sup>3</sup>个单元格的MeshBlocks。同样，必须考虑灵活性和性能之间的平衡来设置MeshBlocks的大小，并且一般来说，建议使用16<sup>3</sup>个或更多的单元来提高性能。请注意，这是一个非常耗时的计算，因此最好使用MPI并行化。或者，您可以在2D中执行此操作，方法是在`<mesh>`和`<meshblock>`中将nx3设置为1。

在模拟开始时，代码检查初始条件并迭代地生成更精细的网格级别，以确保初始网格结构满足细化条件。如果初始化创建了大量MeshBlock，代码通常会显示以下警告。如果在预期之中，则可以忽略此消息。
```shell
### Warning in Mesh::Initialize
The number of MeshBlocks increased more than twice during initialization.
More computing power than you expected may be required.
```

在模拟运行时，AMR将根据提供的细化条件创建并销毁更精细的MeshBlock。

可视化可以使用VisIt以与SMR案例相同的方式来完成。但是，由于VisIt使用[XDMF](http://www.xdmf.org/index.php/Main_Page)阅读器/插件，当您使用时间栏查找时，可能会遇到一些麻烦。当MeshBlocks的数量在时间步长之间增加时，VisIt只会显示与前一时间步骤一样多的MeshBlocks。在这种情况下，只需单击“重新打开”按钮即可重新加载XDMF文件。 当MeshBlocks数量减少时，VisIt会崩溃但不会出现恐慌。 再次单击“ReOpen”按钮，然后单击“Draw”按钮来恢复绘制失败图。我们正在寻找更好的可视化方法。

下面，使用默认的“hot”颜色表以对数刻度显示`t=0.5`时的压力解。三维MHD冲击波在包含8x8x8个MeshBlocks的64x64x64基本网格上求解。

![使用AMR的爆炸波](images/amrblast.png)

#### 改善AMR细化条件

在上图中，您可以看到求解器已经细化了几乎所有的原始MeshBlock。通常，AMR需要针对特定问题进行微调。上面使用的细化条件是针对DMR问题设计的，它基于曲率或二阶导数进行细化。我们希望设计一种更具区别性的细化条件，来对爆炸波已经经过的区域的取消细化。狭窄的条件可以减少MeshBlock的数量和输出文件的计算代价/大小，而不会显著增加数值误差。

在爆炸波问题中，自然希望求解冲击波，因此让我们实现基于压力梯度的条件（使用一阶导数）。打开`src/pgen/blast.cpp`并用以下版本替换以前的`RefinementCondition()`函数：

```C++
// refinement condition: check the pressure gradient
int RefinementCondition(MeshBlock *pmb)
{
  AthenaArray<Real> &w = pmb->phydro->w;
  Real maxeps=0.0;
  Real dx = pmb->pcoord->dx1f(0);
  for(int k=pmb->ks-1; k<=pmb->ke+1; k++) {
    for(int j=pmb->js-1; j<=pmb->je+1; j++) {
      for(int i=pmb->is-1; i<=pmb->ie+1; i++) {
        Real eps= sqrt(SQR(0.5*(w(IPR,k,j,i+1)-w(IPR,k,j,i-1)))
                      +SQR(0.5*(w(IPR,k,j+1,i)-w(IPR,k,j-1,i)))
                      +SQR(0.5*(w(IPR,k+1,j,i)-w(IPR,k-1,j,i))))/w(IPR,k,j,i)/dx;
        maxeps = std::max(maxeps, eps);
      }
    }
  }
  if(maxeps > 10.0) return 1;
  if(maxeps < 2.0) return -1;
  return 0;
}
```

注意：新条件是针对3D问题定义的; 在2D冲击波问题的情况下，您需要删除`k+1`和`k-1`项。

结合新的AMR条件使用128x128x128基础网格（8x8x8 MeshBlocks）在`t=0.5`时得到的压力解如下所示，图中使用线性标度的“hot”颜色表。虽然基本网格的分辨率是上述DMR细化条件生成解的绘图的两倍，但现在此解包含域中心和爆炸波阵面之间的粗化（`level=2`）MeshBlocks（最精细MeshBlocks的level=3）。基于相同的64x64x64基本网格，使用此条件生成的`.athdf`和`.athdf.xdmf`输出文件的大小比DMR条件要小得多。

![使用AMR的爆炸波2](images/amr2blast.png)

#### AMR实例的计算成本

上述所有三维AMR示例在笔记本电脑上串行或并行执行，其成本都是不可接受的。如上所述，使用小的8<sup>3</sup>大小的MeshBlock对于计算效率来说是次优的。在包含64<sup>3</sup>或128<sup>3</sup>个单元的未细化网格上，使用任一细化条件，MeshBlock的总数在整个仿真中都可能从1,000到100,000变化。具有大量MeshBlock数的仿真可能会增加挑战和资源需求，包括：内存开销，运行时间消耗以及输出文件的大小和/或数量。

运行上述示例时，建议在使用并行MPI`-mpi`，Intel编译器`-cxx=icc`和`-float`标志配置以使用单精度值后，在远程集群上运行解算器。为了方便和/或在个人计算机上本地运行，可以修改问题设置在二维中运行（尽管MHD爆炸问题的动态将与上述图像不同）。

为了说明问题的规模，我们现在列出上述三维AMR示例的一些要求：
- 在具有4x双通道节点，总共80个核的Intel Skylake集群上执行时，第二个AMR细化条件测试问题在128<sup>3</sup>的网格上求解花费了5个多小时。生成的11对时间片输出`.athdf`和`.athdf.xdmf`文件的大小介于80/17MB和1024/220MB之间。
- 由于VisIt中XDMF阅读器/插件的问题（从版本2.13.2/2018年7月开始），打开大于1,000个MeshBlocks的.athdf.xdmf文件可能需要几分钟时间并导致软件崩溃。在尝试处理.athdf.xdmf文件中的数百万行XML元数据时，VisIt开发团队注意到了插件的这些问题。
- 对于带有AMR条件的64<sup>3</sup>问题，使用双精度浮点值操作时的内存要求超过16GB。

---

[[继续教程狭义和广义相对论|相对论]]