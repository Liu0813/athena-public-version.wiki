让我们转向多维问题。在这里，我们以Orszag-Tang涡旋作为标准的MHD测试问题。若要运行此问题，请按照下列步骤操作。

1. 从代码根目录配置与构建代码。
```shell
python configure.py --prob orszag_tang -b --flux hlld
Your Athena++ distribution has now been configured with the following options:
  Problem generator:       orszag_tang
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
  Compiler and flags:      g++  -O3
  Debug flags:             OFF
  Linker flags:
  MPI parallelism:         OFF
  OpenMP parallelism:      OFF
  HDF5 Output:             OFF
> make clean
> make
```

2. 进入工作目录并复制示例输入文件。
```shell
> cd ~/work
> cp ~/athena/inputs/mhd/athinput.orszag_tang .
```

3. 运行仿真
```shell
> ~/athena/bin/athena -i athinput.orszag-tang
RootGrid = 1 x 1 x 1
MeshBlock 0, rank = 0, lx1 = 0, lx2 = 0, lx3 = 0, level = 0
is=2 ie=201 x1min=0 x1max=1
js=2 je=201 x2min=0 x2max=1
ks=0 ke=0 x3min=-0.5 x3max=0.5

Setup complete, entering main loop...

cycle=0 time=0.00000000000000e+00 dt=9.03105842872373e-04
cycle=1 time=9.03105842872373e-04 dt=9.02542136923221e-04
...
cycle=1349 time=1.00000000000000e+00 dt=7.14611252872963e-04

Terminating on time limit
time=1.00000000000000e+00 cycle=1349
tlim=1.00000000000000e+00 nlim=-1

cpu time used  = 9.56800003051758e+01
zone-cycles/cpu_second = 5.63963187500000e+05
```
运行结束后，代码应该生成大量的VTK输出文件。

4. 结果分析与可视化。

您可以使用自己喜欢的可读取VTK文件的可视化软件，但在这里我们将解释如何使用[VisIt](https://wci.llnl.gov/simulation/computer-codes/visit/)（2.10，2015年10月发布）可视化数据。有关详细信息，另请参阅[[分析工具]]。