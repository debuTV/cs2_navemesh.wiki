这里会告诉你每个设置的作用，默认参数来自于de_dust2，能够兼顾寻路效率和细节处理。

# 世界相关设置
##### origin

包含三个数值{x,y,z}，表示navmesh生成时的起点，生成navmesh时，想象有一个盒子包住了所有需要生成nav的地方，origin表示这个盒子的最小坐标。

# Recast设置

导航网格生成相关设置

### 体素化参数

##### MESH_CELL_SIZE_XY

将世界切成很多网格，每个网格从上往下看的大小
过大：生成速度快，但是细节丢失。
过小：生成速度慢，但是细节丰富。

##### MESH_CELL_SIZE_Z

进行过优化后，此项数值无意义，不影响生成效率，默认为1
##### MESH_WORLD_SIZE_XY和MESH_WORLD_SIZE_Z

要保证origin+MESH_WORLD_SIZE_XY能够覆盖住需要导航的区域，并且留出一定高度，让人物能够站立。
##### MESH_OPTIMIZATION_1

优化1：是否修剪掉info_target不能去的体素
如果值为true，则会获取targetname:navmesh，info_target的坐标，并根据这个坐标，删除不能到达的区域。

##### MESH_OPTIMIZATION_2

优化2: 忽略边界旁边1个体素，防止出现爬墙,这个选项需要CELL_SIZE足够小，(当出现耳割法错误时推荐开启)

##### MESH_OPTIMIZATION_3

优化3: 忽略三个方向都是边界的体素，没有开的必要。

##### MESH_ERODE_RADIUS

腐蚀半径，如果一个区域应该不能被走到，但优化1未去除，可以增加此值，每增加1，会从边界开始往内删除一格体素。

##### MESH_HOLE_FILLING

体素化时，生成的检测球体的半径为MESH_CELL_SIZE_XY / 2+ MESH_HOLE_FILLING，如果不想通过小缝隙，可以考虑增加此值。

### 区域生成参数

##### REGION_MERGE_AREA

合并区域阈值（体素单位），小于这个值的区域会被其他区域吞并

##### REGION_MIN_AREA

最小区域面积（体素单位），小于这个值的区域会被舍弃。

### 轮廓生成参数

##### CONT_MAX_ERROR

原始点到简化后边的最大允许偏离距离（长度），太大会导致轮廓偏离可行走区域，太小，会导致轮廓生成的多边形很多。

### 多边形网格配置

##### POLY_BIG_TRI
使用耳割法时，每次割周长最短的，防止出现细长三角形

##### POLY_MAX_VERTS_PER_POLY

每个多边形的最大顶点数，太大FUNNEL会耗时，太少，生成的三角形太多，寻路会耗时。

##### POLY_MERGE_LONGEST_EDGE_FIRST

优先合并最长边，让最后的多边形趋于肥大

##### POLY_DETAIL_SAMPLE_DIST

构建细节网格时，相邻采样点之间的“间距”,选3耗时比较合适

##### POLY_DETAIL_HEIGHT_ERROR

构建细节网格时，采样点和计算点之差如果小于这个高度阈值就跳过

### 其他参数

##### MAX_WALK_HEIGHT

怪物最大可行走高度（体素单位）

##### MAX_JUMP_HEIGHT

怪物最大可跳跃高度（体素单位）

##### AGENT_RADIUS

人物通过所需宽度大小（体素单位）

##### AGENT_HEIGHT

人物高度（体素单位）

### 生成参数

##### PRINT_NAV_MESH

是否打印导航网格，当导航生成参数确定后可打印。

##### LOAD_STATIC_MESH

是否载入静态导航网格，载入静态网格时，只能LOAD_DEBUG

# Debug设置

尽量不要同时开启。

##### MESH_DEBUG

对应体素化过程，开启后会在游戏中显示每个span的地板。

##### REGION_DEBUG

对应区域生成，开启后会显示出每个体素所属区域颜色。

##### CONTOUR_DEBUG

对应轮廓生成，显示区域简化后的轮廓。

##### POLY_DEBUG

对应多边形生成过程，显示最后合并过的三角形。

##### POLY_DETAIL_DEBUG

显示最后的细节多边形

##### JUMP_LINK_DEBUG

对应跳点生成部分，显示跳点。

##### LOAD_DEBUG

载入静态数据时可开启，查看是否导入成功。

# Detour设置

寻路相关设置。

### A*寻路参数

##### ASTAR_OPTIMIZATION_1

是否预计算距离，推荐多边形在2000及以下可以打开，加速效果不是很明显，占用内存为n^2。

##### ASTAR_BLOCK_SIZE

多边形分块大小，查找点所在多边形时需要，数值越小消耗内存越多，同时查找速度越快。

##### ASTAR_HEURISTIC_SCALE

A*启发式代价倍率。

### Funnel参数

##### FUNNEL_DISTANCE

拉直的路径距离边缘多远(0-100，百分比，100%意味着只能走边的中点)。

### 高度修正参数

##### ADJUST_HEIGHT_DISTANCE

路径中每隔这个距离增加一个点，用于修正高度，如果高度变化足够剧烈，会自动在这个距离的一半额外生成一个点