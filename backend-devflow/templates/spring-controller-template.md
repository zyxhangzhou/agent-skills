# SpringBoot 控制层模板

## Controller层（控制层）

```java
package com.example.modules.服务名.controller;

import java.util.List;

import javax.annotation.Resource;

import org.springframework.validation.annotation.Validated;
import org.springframework.web.bind.annotation.RestController;

import lombok.extern.slf4j.Slf4j;
import com.example.modules.common.vo.Pager;
import com.example.modules.common.vo.ResponseVO;
import com.example.modules.服务名.api.req.实体创建Req;
import com.example.modules.服务名.api.req.实体查询Req;
import com.example.modules.服务名.api.req.实体更新Req;
import com.example.modules.服务名.api.service.实体Api;
import com.example.modules.服务名.api.vo.实体VO;
import com.example.modules.服务名.service.实体Service;

/**
 * <p>
 * 控制层实现
 * </p>
 *
 * @author developer
 * @since 2023-01-01
 */
@Slf4j
@RestController
public class 实体Controller extends BaseController implements 实体Api {

    @Resource
    private 实体Service 实体ServiceField;

    /**
     * 分页查询实体
     *
     * @param param 查询参数
     * @return 分页结果
     */
    @Override
    public ResponseVO<Pager<实体VO>> list(final 实体查询Req param) {
        Pager<实体VO> result = 实体ServiceField.pageQuery(param);
        return ResponseVO.success(result);
    }

    /**
     * 根据ID查询实体
     *
     * @param id 主键ID
     * @return 实体信息
     */
    @Override
    public ResponseVO<实体VO> get(String id) {
        实体VO result = 实体ServiceField.getById(id);
        return ResponseVO.success(result);
    }

    /**
     * 批量查询实体
     *
     * @param ids ID列表
     * @return 实体列表
     */
    @Override
    public ResponseVO<List<实体VO>> batch(List<String> ids) {
        List<实体VO> result = 实体ServiceField.listByIds(ids);
        return ResponseVO.success(result);
    }

    /**
     * 创建实体
     *
     * @param req 创建请求
     * @return 创建结果
     */
    @Override
    public ResponseVO<实体VO> create(@Validated 实体创建Req req) {
        实体VO result = 实体ServiceField.create(req);
        return ResponseVO.success(result);
    }

    /**
     * 更新实体
     *
     * @param req 更新请求
     * @return 更新结果
     */
    @Override
    public ResponseVO<实体VO> update(@Validated 实体更新Req req) {
        实体VO result = 实体ServiceField.update(req.getId(), req);
        return ResponseVO.success(result);
    }

    /**
     * 删除实体
     *
     * @param id 主键ID
     * @return 删除结果
     */
    @Override
    public ResponseVO<Boolean> delete(String id) {
        boolean result = 实体ServiceField.delete(id);
        return ResponseVO.success(result);
    }

    /**
     * 自定义业务接口示例
     *
     * @param param 业务参数
     * @return 业务结果
     */
    @Override
    public ResponseVO<Object> customOperation(String param) {
        // 这里调用业务逻辑服务
        Object result = 实体ServiceField.customOperation(param);
        return ResponseVO.success(result);
    }
} 