# SpringBoot 服务层模板

## Service层（业务逻辑层）

```java
package com.example.modules.服务名.service;

import java.time.LocalDateTime;
import java.util.ArrayList;
import java.util.List;
import java.util.Objects;
import java.util.stream.Collectors;

import javax.annotation.Resource;

import org.apache.commons.collections4.CollectionUtils;
import org.apache.commons.lang3.StringUtils;
import org.springframework.beans.BeanUtils;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import com.baomidou.mybatisplus.core.metadata.IPage;
import com.baomidou.mybatisplus.extension.plugins.pagination.Page;

import lombok.extern.slf4j.Slf4j;
import com.example.modules.common.exception.BizException;
import com.example.modules.common.util.BeanUtil;
import com.example.modules.common.vo.Pager;
import com.example.modules.common.vo.ResponseVO;
import com.example.modules.服务名.api.req.实体请求DTO;
import com.example.modules.服务名.api.stereotype.错误码枚举;
import com.example.modules.服务名.api.vo.实体VO;
import com.example.modules.服务名.entity.实体类名称;
import com.example.modules.服务名.manager.实体Manager;

/**
 * <p>
 * 业务逻辑层实现
 * </p>
 *
 * @author developer
 * @since 2023-01-01
 */
@Slf4j
@Service
public class 服务名称Service extends CoreService {
    
    @Resource
    private 实体Manager 实体ManagerField;
    
    /**
     * 根据ID查询
     *
     * @param id 主键ID
     * @return 实体VO
     */
    public 实体VO getById(String id) {
        if (StringUtils.isBlank(id)) {
            return null;
        }
        
        实体类名称 entity = 实体ManagerField.getById(id);
        if (entity == null) {
            return null;
        }
        
        return convert(entity);
    }
    
    /**
     * 批量查询
     *
     * @param ids ID列表
     * @return 实体VO列表
     */
    public List<实体VO> listByIds(List<String> ids) {
        if (CollectionUtils.isEmpty(ids)) {
            return new ArrayList<>();
        }
        
        List<实体类名称> entityList = 实体ManagerField.listByIds(ids);
        if (CollectionUtils.isEmpty(entityList)) {
            return new ArrayList<>();
        }
        
        return entityList.stream().map(this::convert).collect(Collectors.toList());
    }
    
    /**
     * 分页查询
     *
     * @param fieldName 字段名
     * @param fieldValue 字段值
     * @param pageNumber 页码
     * @param pageSize 每页大小
     * @return 分页结果
     */
    public Pager<实体VO> pageByField(String fieldName, Object fieldValue, int pageNumber, int pageSize) {
        IPage<实体类名称> page = 实体ManagerField.pageByField(fieldName, fieldValue, pageNumber, pageSize);
        
        List<实体VO> records = page.getRecords().stream().map(this::convert).collect(Collectors.toList());
        
        Pager<实体VO> pager = Pager.instance(pageNumber, pageSize);
        pager.setTotalPages(page.getPages());
        pager.setTotalItems(page.getTotal());
        pager.setContents(records);

        return pager;
    }
    
    /**
     * 创建实体
     *
     * @param req 请求DTO
     * @return 创建后的实体VO
     */
    @Transactional(rollbackFor = Exception.class)
    public 实体VO create(实体请求DTO req) {
        // 参数校验
        if (req == null) {
            throw new BizException(错误码枚举.PARAM_ERROR);
        }
        
        // 业务校验
        // ... 此处可以加入特定业务校验逻辑
        
        // 转换为实体
        实体类名称 entity = new 实体类名称();
        BeanUtils.copyProperties(req, entity);
        
        // 设置默认值
        entity.setCreatedTime(LocalDateTime.now());
        entity.setLastModified(LocalDateTime.now());
        
        // 保存实体
        boolean success = 实体ManagerField.save(entity);
        if (!success) {
            throw new BizException(错误码枚举.SYSTEM_ERROR);
        }
        
        // 返回创建后的实体
        return convert(entity);
    }
    
    /**
     * 更新实体
     *
     * @param id 主键ID
     * @param req 请求DTO
     * @return 更新后的实体VO
     */
    @Transactional(rollbackFor = Exception.class)
    public 实体VO update(String id, 实体请求DTO req) {
        // 参数校验
        if (StringUtils.isBlank(id) || req == null) {
            throw new BizException(错误码枚举.PARAM_ERROR);
        }
        
        // 查询实体
        实体类名称 entity = 实体ManagerField.getById(id);
        if (entity == null) {
            throw new BizException(错误码枚举.ENTITY_NOT_FOUND);
        }
        
        // 业务校验
        // ... 此处可以加入特定业务校验逻辑
        
        // 更新实体
        BeanUtils.copyProperties(req, entity);
        entity.setLastModified(LocalDateTime.now());
        
        boolean success = 实体ManagerField.update(entity);
        if (!success) {
            throw new BizException(错误码枚举.SYSTEM_ERROR);
        }
        
        // 返回更新后的实体
        return convert(entity);
    }
    
    /**
     * 删除实体
     *
     * @param id 主键ID
     * @return 是否成功
     */
    @Transactional(rollbackFor = Exception.class)
    public boolean delete(String id) {
        // 参数校验
        if (StringUtils.isBlank(id)) {
            throw new BizException(错误码枚举.PARAM_ERROR);
        }
        
        // 查询实体
        实体类名称 entity = 实体ManagerField.getById(id);
        if (entity == null) {
            throw new BizException(错误码枚举.ENTITY_NOT_FOUND);
        }
        
        // 业务校验
        // ... 此处可以加入特定业务校验逻辑
        
        // 执行删除
        return 实体ManagerField.delete(id);
    }
    
    /**
     * 实体转换为VO
     *
     * @param entity 实体对象
     * @return VO对象
     */
    private 实体VO convert(实体类名称 entity) {
        if (entity == null) {
            return null;
        }
        
        实体VO vo = new 实体VO();
        BeanUtils.copyProperties(entity, vo);
        
        // 可以在此处添加额外的转换逻辑
        
        return vo;
    }
} 