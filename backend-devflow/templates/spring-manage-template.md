# SpringBoot 数据访问层模板

## DAO层（Data Access Object）

```java
package com.example.modules.服务名.dao.auto;

import com.baomidou.mybatisplus.core.mapper.BaseMapper
import com.example.modules.服务名.entity.实体类名称;

/**
 * <p>
 * DAO描述
 * </p>
 *
 * @author developer
 * @since 2023-01-01
 */
public interface 实体名称AutoDao extends BaseMapper<实体类名称> {
    
    // 这里可以定义一些自定义的查询方法
    // 复杂的SQL可以通过XML方式实现
}
```

## Manager层（业务数据访问层）

```java
package com.example.modules.服务名.manager;

import java.time.LocalDateTime;
import java.util.ArrayList;
import java.util.List;
import java.util.Objects;

import org.apache.commons.collections4.CollectionUtils;
import org.apache.commons.lang3.StringUtils;
import org.springframework.stereotype.Repository;

import com.baomidou.dynamic.datasource.annotation.DS;
import com.baomidou.mybatisplus.core.conditions.query.LambdaQueryWrapper;
import com.baomidou.mybatisplus.core.conditions.query.QueryWrapper;
import com.baomidou.mybatisplus.core.conditions.update.UpdateWrapper;
import com.baomidou.mybatisplus.core.metadata.IPage;
import com.baomidou.mybatisplus.core.toolkit.Wrappers;
import com.baomidou.mybatisplus.extension.plugins.pagination.Page;

import lombok.extern.slf4j.Slf4j;
import com.example.cache.annotation.CacheClearItem;
import com.example.cache.annotation.CacheObject;
import com.example.cache.annotation.CachesClear;
import com.example.cache.enums.ClearType;
import com.example.modules.common.web.service.impl.CrudServiceImpl;
import com.example.modules.服务名.constant.CacheV2Key;
import com.example.modules.服务名.constant.DataSourceType;
import com.example.modules.服务名.dao.auto.实体名称AutoDao;
import com.example.modules.服务名.entity.实体类名称;

/**
 * <p>
 * 业务数据访问层实现
 * </p>
 *
 * @author developer
 * @since 2023-01-01
 */
@Slf4j
@Repository
@DS(DataSourceType.主数据源)
public class 实体名称Manager extends CrudServiceImpl<实体名称AutoDao, 实体类名称> {
    
    /**
     * 根据ID查询实体
     *
     * @param id 主键ID
     * @return 实体对象
     */
    @CacheObject(prefix = CacheV2Key.ENTITY_KEY_PREFIX, key = "#id", expire = 24 * 3600, cacheEmptyValue = false)
    public 实体类名称 getById(String id) {
        return this.baseMapper.selectById(id);
    }
    
    /**
     * 批量查询实体
     *
     * @param ids ID列表
     * @return 实体列表
     */
    public List<实体类名称> listByIds(List<String> ids) {
        if (CollectionUtils.isEmpty(ids)) {
            return new ArrayList<>();
        }
        return this.baseMapper.selectBatchIds(ids);
    }
    
    /**
     * 根据条件查询单个对象
     *
     * @param fieldName 字段名
     * @param fieldValue 字段值
     * @return 实体对象
     */
    public 实体类名称 getByField(String fieldName, Object fieldValue) {
        QueryWrapper<实体类名称> wrapper = Wrappers.query();
        wrapper.eq(fieldName, fieldValue);
        wrapper.last("limit 1");
        return getOne(wrapper);
    }
    
    /**
     * 根据条件查询列表
     *
     * @param fieldName 字段名
     * @param fieldValue 字段值
     * @return 实体列表
     */
    public List<实体类名称> listByField(String fieldName, Object fieldValue) {
        QueryWrapper<实体类名称> wrapper = Wrappers.query();
        wrapper.eq(fieldName, fieldValue);
        return list(wrapper);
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
    public IPage<实体类名称> pageByField(String fieldName, Object fieldValue, int pageNumber, int pageSize) {
        Page<实体类名称> page = new Page<>(pageNumber, pageSize);
        QueryWrapper<实体类名称> wrapper = Wrappers.query();
        wrapper.eq(fieldName, fieldValue);
        return page(page, wrapper);
    }
    
    /**
     * 创建实体
     *
     * @param entity 实体对象
     * @return 是否成功
     */
    public boolean save(实体类名称 entity) {
        entity.setCreatedTime(LocalDateTime.now());
        entity.setLastModified(LocalDateTime.now());
        return this.baseMapper.insert(entity) > 0;
    }
    
    /**
     * 更新实体
     *
     * @param entity 实体对象
     * @return 是否成功
     */
    @CachesClear(value = {
        @CacheClearItem(prefix = CacheV2Key.ENTITY_KEY_PREFIX, key = "#entity.id", clearType = ClearType.KEY)
    })
    public boolean update(实体类名称 entity) {
        entity.setLastModified(LocalDateTime.now());
        return this.baseMapper.updateById(entity) > 0;
    }
    
    /**
     * 更新指定字段
     *
     * @param id 主键
     * @param fieldName 字段名
     * @param fieldValue 字段值
     * @return 是否成功
     */
    @CachesClear(value = {
        @CacheClearItem(prefix = CacheV2Key.ENTITY_KEY_PREFIX, key = "#id", clearType = ClearType.KEY)
    })
    public boolean updateField(String id, String fieldName, Object fieldValue) {
        UpdateWrapper<实体类名称> wrapper = Wrappers.update();
        wrapper.set(fieldName, fieldValue);
        wrapper.set(实体类名称.LAST_MODIFIED, LocalDateTime.now());
        wrapper.eq(实体类名称.ID, id);
        return update(wrapper);
    }
    
    /**
     * 删除实体
     *
     * @param id 主键
     * @return 是否成功
     */
    @CachesClear(value = {
        @CacheClearItem(prefix = CacheV2Key.ENTITY_KEY_PREFIX, key = "#id", clearType = ClearType.KEY)
    })
    public boolean delete(String id) {
        return this.baseMapper.deleteById(id) > 0;
    }
} 