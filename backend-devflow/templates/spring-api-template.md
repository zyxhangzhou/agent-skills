# SpringBoot API层模板

## API接口定义

```java
package com.example.modules.服务名.api.service;

import java.util.List;

import org.springframework.cloud.openfeign.FeignClient;
import org.springframework.validation.annotation.Validated;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestBody;
import org.springframework.web.bind.annotation.RequestParam;

import com.example.modules.common.api.fallback.GlobalFallbackFactory;
import com.example.modules.common.constant.Modules;
import com.example.modules.common.vo.Pager;
import com.example.modules.common.vo.ResponseVO;
import com.example.modules.服务名.api.Module;
import com.example.modules.服务名.api.req.实体创建Req;
import com.example.modules.服务名.api.req.实体查询Req;
import com.example.modules.服务名.api.req.实体更新Req;
import com.example.modules.服务名.api.vo.实体VO;

/**
 * <p>
 * API接口描述
 * </p>
 *
 * @author developer
 * @since 2023-01-01
 */
@FeignClient(url = Module.FEIGN_URL_CONFIG, name = Module.SERVICE_NAME, contextId = 实体Api.CONTEXT_ID,
        fallbackFactory = GlobalFallbackFactory.class)
public interface 实体Api {
    
    String CONTEXT_ID = "实体ApiService";
    
    String PREFIX = "/v1/实体路径";
    
    /**
     * 分页查询实体
     *
     * @param param 查询参数
     * @return 分页结果
     */
    @GetMapping(PREFIX + Modules.Suffix.LIST)
    ResponseVO<Pager<实体VO>> list(@SpringQueryMap final 实体查询Req param);
    
    /**
     * 根据ID查询实体
     *
     * @param id 主键ID
     * @return 实体信息
     */
    @GetMapping(PREFIX + Modules.Suffix.GET)
    ResponseVO<实体VO> get(@RequestParam("id") String id);
    
    /**
     * 批量查询实体
     *
     * @param ids ID列表
     * @return 实体列表
     */
    @GetMapping(PREFIX + Modules.Suffix.BATCH)
    ResponseVO<List<实体VO>> batch(@RequestParam("ids") List<String> ids);
    
    /**
     * 创建实体
     *
     * @param req 创建请求
     * @return 创建结果
     */
    @PostMapping(PREFIX + Modules.Suffix.CREATE)
    ResponseVO<实体VO> create(@Validated @RequestBody 实体创建Req req);
    
    /**
     * 更新实体
     *
     * @param req 更新请求
     * @return 更新结果
     */
    @PostMapping(PREFIX + Modules.Suffix.UPDATE)
    ResponseVO<实体VO> update(@Validated @RequestBody 实体更新Req req);
    
    /**
     * 删除实体
     *
     * @param id 主键ID
     * @return 删除结果
     */
    @PostMapping(PREFIX + Modules.Suffix.DELETE)
    ResponseVO<Boolean> delete(@RequestParam("id") String id);
    
    /**
     * 自定义业务接口示例
     *
     * @param param 业务参数
     * @return 业务结果
     */
    @PostMapping(PREFIX + "/customOperation")
    ResponseVO<Object> customOperation(@RequestParam("param") String param);
}
```

## 请求对象（Request）

```java
package com.example.modules.服务名.api.req;

import java.io.Serializable;
import java.time.LocalDateTime;

import javax.validation.constraints.NotBlank;
import javax.validation.constraints.NotNull;
import javax.validation.constraints.Size;

import lombok.Data;

/**
 * <p>
 * 实体创建请求
 * </p>
 *
 * @author developer
 * @since 2023-01-01
 */
@Data
public class 实体创建Req implements Serializable {
    
    private static final long serialVersionUID = 1L;
    
    /**
     * 名称
     */
    @NotBlank(message = "名称不能为空")
    @Size(max = 50, message = "名称长度不能超过50")
    private String name;
    
    /**
     * 描述
     */
    @Size(max = 200, message = "描述长度不能超过200")
    private String description;
    
    /**
     * 状态
     */
    @NotNull(message = "状态不能为空")
    private Integer status;
}
```

```java
package com.example.modules.服务名.api.req;
import java.io.Serializable;
import lombok.Data;
import com.example.modules.common.req.PageQuery;

/**
 * <p>
 * 实体查询请求
 * </p>
 *
 * @author developer
 * @since 2023-01-01
 */
@Data
public class 实体分页查询Req extends PageQuery {
    
    private static final long serialVersionUID = 1L;
    
    /**
     * 名称，模糊匹配
     */
    private String name;
    
    /**
     * 状态
     */
    private Integer status;
}
```

```java
package com.example.modules.服务名.api.req;

import java.io.Serializable;
import java.time.LocalDateTime;

import javax.validation.constraints.NotBlank;
import javax.validation.constraints.NotNull;
import javax.validation.constraints.Size;

import lombok.Data;

/**
 * <p>
 * 实体更新请求
 * </p>
 *
 * @author developer
 * @since 2023-01-01
 */
@Data
public class 实体更新Req implements Serializable {
    
    private static final long serialVersionUID = 1L;
    
    /**
     * 主键ID
     */
    @NotBlank(message = "ID不能为空")
    private String id;
    
    /**
     * 名称
     */
    @Size(max = 50, message = "名称长度不能超过50")
    private String name;
    
    /**
     * 描述
     */
    @Size(max = 200, message = "描述长度不能超过200")
    private String description;
    
    /**
     * 状态
     */
    private Integer status;
}
``` 