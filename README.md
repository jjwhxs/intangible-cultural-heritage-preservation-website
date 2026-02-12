### 系统介绍
基于SpringBoot和Vue实现的非遗传承网站采用前后端分离的架构方式，系统设计了两种角色，分别是用户、管理员，每种角色拥有不同的菜单权限，用户可以在系统前台中进行注册、登录、首页、非遗作品、传承人、活动中心、在线课程、手办商城、AI助手、个人中心、我的订单等功能模块的操作，管理员可以在系统后台中进行登录、首页、用户管理、非遗作品管理、传承人管理、活动管理、课程管理、商品分类管理、商品管理、订单管理、退款管理等功能模块的操作。

### 技术选型
开发工具：idea2022.3+webstorm2021.1

运行环境：jdk17+maven3.6.3+mysql8.0+nodejs18.16.0

服务端技术：springboot+mybatis-plus+jwt+fastjson+spring-ai

前端技术：html+css+vue+axios+element-ui+echarts

### 成果展示
系统登录/注册
<img width="1900" height="1025" alt="系统登录注册" src="https://github.com/user-attachments/assets/8bf91e14-7439-4782-b3b0-f792e0afa55f" />

前台系统->首页
<img width="1910" height="4171" alt="前台-首页" src="https://github.com/user-attachments/assets/bce006a9-3db8-4c4c-b407-69b53aa75e97" />

前台系统->非遗作品
<img width="1910" height="1950" alt="前台-非遗作品" src="https://github.com/user-attachments/assets/babdc148-7124-4248-99d8-e52304688590" />

前台系统->传承人
<img width="1910" height="1660" alt="前台-传承人" src="https://github.com/user-attachments/assets/342e0c59-5553-4191-8042-606b5d493876" />

前台系统->活动中心
<img width="1910" height="1383" alt="前台-活动中心" src="https://github.com/user-attachments/assets/e4902498-4b54-4701-ba35-bc55f7bd59ab" />

前台系统->在线课程
<img width="1910" height="1471" alt="前台-在线课程" src="https://github.com/user-attachments/assets/987bd818-6603-4003-8caa-cda020b2c938" />

前台系统->手办商城
<img width="1910" height="3145" alt="前台-手办商场" src="https://github.com/user-attachments/assets/3b4604ea-534a-4cff-ba04-3ea860432f96" />

前台系统->AI助手
<img width="1910" height="1215" alt="前台-AI助手" src="https://github.com/user-attachments/assets/8de02fac-1344-4f6c-9f21-5c952e99ae57" />

前台系统->个人中心
<img width="1910" height="1731" alt="前台-个人中心" src="https://github.com/user-attachments/assets/a34c2129-1a33-4eb2-ba3f-67c58aadf75c" />

前台系统->我的订单
<img width="1910" height="2921" alt="前台-我的订单" src="https://github.com/user-attachments/assets/29dc745e-9968-4c06-a47f-32c46b478c8d" />

后台系统->首页
<img width="1910" height="1663" alt="后台-首页" src="https://github.com/user-attachments/assets/2e6f49fc-f9e8-4b1a-8288-7e82507c49cd" />

后台系统->用户管理
<img width="1900" height="1026" alt="后台-用户管理" src="https://github.com/user-attachments/assets/84d5eaf5-41f6-4b10-8baa-b1db9841a059" />

后台系统->非遗作品管理
<img width="1901" height="1025" alt="后台-非遗作品管理" src="https://github.com/user-attachments/assets/ab68b4eb-ee90-4dcb-9326-52075d410b5a" />

后台系统->传承人管理
<img width="1900" height="1021" alt="后台-传承人管理" src="https://github.com/user-attachments/assets/c7c7a4d5-199e-4bda-8edc-ced476284746" />

后台系统->活动管理
<img width="1900" height="1021" alt="后台-活动管理" src="https://github.com/user-attachments/assets/6d3eaaf8-e976-400c-8564-4751ccd4b6ef" />

后台系统->课程管理
<img width="1910" height="1160" alt="后台-课程管理" src="https://github.com/user-attachments/assets/f670dbd9-0277-4cbc-aba4-4cb62add5e56" />

后台系统->商品分类
<img width="1910" height="1311" alt="后台-商品分类" src="https://github.com/user-attachments/assets/2ce94079-c2a5-4585-8b40-f9079a48efb4" />

后台系统->商品管理
<img width="1936" height="1757" alt="后台-商品管理" src="https://github.com/user-attachments/assets/6a69f060-459a-4e2b-b245-ac388473564a" />

后台系统->订单管理
<img width="1910" height="1202" alt="后台-订单管理" src="https://github.com/user-attachments/assets/3cdffcf1-a8e9-4eb0-8ea2-ae7b214c0da1" />

后台系统->退款管理
<img width="1899" height="1021" alt="后台-退款管理" src="https://github.com/user-attachments/assets/5548bb73-8142-4cfb-80e3-a5fd6a31a28f" />

### 源码展示
@Tag(name = "非遗作品管理", description = "非遗作品的增删改查、发布、下架等操作")

@RequestMapping("/heritage-item")

@RestController

@Slf4j

@Validated

public class HeritageItemController {

    @Resource
    private HeritageItemService heritageItemService;

    /**
     * 创建非遗作品
     */
    @Operation(summary = "创建非遗作品", description = "创建新的非遗作品")
    @PostMapping("/create")
    public Result<HeritageItemDetailResponseDTO> createHeritageItem(
            @Valid @RequestBody HeritageItemCreateCommandDTO createDTO) {
        log.info("创建非遗作品请求: title={}, category={}", createDTO.getTitle(), createDTO.getCategory());
        HeritageItemDetailResponseDTO response = heritageItemService.createHeritageItem(createDTO);
        return Result.success("作品创建成功", response);
    }

    /**
     * 根据ID获取非遗作品详情
     */
    @Operation(summary = "获取作品详情", description = "根据作品ID获取详细信息")
    @GetMapping("/{itemId}")
    public Result<HeritageItemDetailResponseDTO> getHeritageItemById(
            @Parameter(description = "作品ID") @PathVariable String itemId) {
        log.info("获取作品详情请求: itemId={}", itemId);
        HeritageItemDetailResponseDTO response = heritageItemService.getHeritageItemById(itemId);
        return Result.success(response);
    }

    /**
     * 分页查询非遗作品列表
     */
    @Operation(summary = "分页查询作品列表", description = "根据条件分页查询非遗作品列表")
    @GetMapping("/page")
    public Result<Page<HeritageItemDetailResponseDTO>> getHeritageItemPage(
            @Parameter(description = "当前页") @RequestParam(defaultValue = "1") Integer currentPage,
            @Parameter(description = "每页大小") @RequestParam(defaultValue = "10") Integer size,
            @Parameter(description = "标题关键词") @RequestParam(required = false) String title,
            @Parameter(description = "类别") @RequestParam(required = false) String category,
            @Parameter(description = "地区") @RequestParam(required = false) String region,
            @Parameter(description = "状态") @RequestParam(required = false) Integer status,
            @Parameter(description = "创建人ID") @RequestParam(required = false) String creatorId,
            @Parameter(description = "开始时间") @RequestParam(required = false) String startDate,
            @Parameter(description = "结束时间") @RequestParam(required = false) String endDate,
            @Parameter(description = "排序字段") @RequestParam(defaultValue = "create_time") String orderBy,
            @Parameter(description = "排序方向") @RequestParam(defaultValue = "desc") String orderDirection) {
        
        log.info("分页查询作品列表: page={}, size={}, title={}, category={}", 
                currentPage, size, title, category);

        HeritageItemListQueryDTO queryDTO = new HeritageItemListQueryDTO();
        queryDTO.setCurrentPage(currentPage);
        queryDTO.setSize(size);
        queryDTO.setTitle(title);
        queryDTO.setCategory(category);
        queryDTO.setRegion(region);
        queryDTO.setStatus(status);
        queryDTO.setCreatorId(creatorId);
        queryDTO.setStartDate(startDate);
        queryDTO.setEndDate(endDate);
        queryDTO.setOrderBy(orderBy);
        queryDTO.setOrderDirection(orderDirection);

        Page<HeritageItemDetailResponseDTO> response = heritageItemService.getHeritageItemPage(queryDTO);
        return Result.success(response);
    }

    /**
     * 更新非遗作品
     */
    @Operation(summary = "更新作品信息", description = "更新非遗作品的基本信息")
    @PutMapping("/{itemId}")
    public Result<HeritageItemDetailResponseDTO> updateHeritageItem(
            @Parameter(description = "作品ID") @PathVariable String itemId,
            @Valid @RequestBody HeritageItemUpdateCommandDTO updateDTO) {
        log.info("更新作品信息请求: itemId={}, title={}", itemId, updateDTO.getTitle());
        HeritageItemDetailResponseDTO response = heritageItemService.updateHeritageItem(itemId, updateDTO);
        return Result.success("作品更新成功", response);
    }

    /**
     * 删除非遗作品
     */
    @Operation(summary = "删除作品", description = "删除指定的非遗作品")
    @DeleteMapping("/{itemId}")
    public Result<Void> deleteHeritageItem(
            @Parameter(description = "作品ID") @PathVariable String itemId) {
        log.info("删除作品请求: itemId={}", itemId);
        heritageItemService.deleteHeritageItem(itemId);
        return Result.success();
    }
    
    /**
     * 获取热门作品列表
     */
    @Operation(summary = "获取热门作品", description = "获取热门的非遗作品列表")
    @GetMapping("/popular")
    public Result<List<HeritageItemDetailResponseDTO>> getPopularItems(
            @Parameter(description = "限制数量") @RequestParam(defaultValue = "10") Integer limit) {
        log.info("获取热门作品请求: limit={}", limit);
        List<HeritageItemDetailResponseDTO> response = heritageItemService.getPopularItems(limit);
        return Result.success(response);
    }

    /**
     * 搜索作品
     */
    @Operation(summary = "搜索作品", description = "根据关键词搜索非遗作品")
    @GetMapping("/search")
    public Result<List<HeritageItemDetailResponseDTO>> searchItems(
            @Parameter(description = "搜索关键词") @RequestParam String keyword,
            @Parameter(description = "限制数量") @RequestParam(defaultValue = "20") Integer limit) {
        log.info("搜索作品请求: keyword={}, limit={}", keyword, limit);
        List<HeritageItemDetailResponseDTO> response = heritageItemService.searchItems(keyword, limit);
        return Result.success(response);
    }

}

### 账号地址及其它说明
1、地址说明

登录页：http://localhost:8802/

2、账号说明

用户：wangwu/123456

管理员：admin/123456

3、目录结构展示

<img width="726" height="171" alt="目录结构" src="https://github.com/user-attachments/assets/5da100da-cc8a-4b26-a05c-538289173bbb" />

4、项目结构展示

<img width="1474" height="1014" alt="项目结构" src="https://github.com/user-attachments/assets/44bd93f4-4007-483a-8608-7c7fb23fdc83" />

5、运行步骤

1）创建数据库、导入sql脚本 

2）修改application.yml中的数据库配置文件，启动服务端

3）在前端工程根目录下打开cmd，执行npm install下载依赖

4）下载完毕后启动前端npm run dev，访问端口

### 获取方式(可远程调试)
访问链接：https://mbd.pub/o/bread/mbd-YZWamJtwZA==

若资源获取失败，可添加happy35596339(vx)或2061772307(qq)进行交流
