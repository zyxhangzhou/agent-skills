# Spring 单元测试模板

## 控制器测试模板

```java
package com.example.modules.user.controller;

import com.fasterxml.jackson.databind.ObjectMapper;
import com.example.common.base.Result;
import com.example.modules.user.api.req.ExampleReq;
import com.example.modules.user.api.vo.ExampleVO;
import com.example.modules.user.service.ExampleService;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;
import org.mockito.InjectMocks;
import org.mockito.Mock;
import org.mockito.MockitoAnnotations;
import org.springframework.http.MediaType;
import org.springframework.test.web.servlet.MockMvc;
import org.springframework.test.web.servlet.setup.MockMvcBuilders;

import java.util.Arrays;
import java.util.List;

import static org.mockito.ArgumentMatchers.any;
import static org.mockito.Mockito.when;
import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.get;
import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.post;
import static org.springframework.test.web.servlet.result.MockMvcResultHandlers.print;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.jsonPath;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.status;

/**
 * <p>
 * 控制器单元测试示例
 * </p>
 *
 * @author tester
 * @since 2023-06-01
 */
public class ExampleControllerTest {

    private MockMvc mockMvc;

    @Mock
    private ExampleService exampleService;

    @InjectMocks
    private ExampleController exampleController;

    private ObjectMapper objectMapper = new ObjectMapper();

    @BeforeEach
    void setUp() {
        MockitoAnnotations.openMocks(this);
        mockMvc = MockMvcBuilders.standaloneSetup(exampleController).build();
    }

    @Test
    void testGet() throws Exception {
        // 准备测试数据
        ExampleVO vo = new ExampleVO();
        vo.setId(1L);
        vo.setName("测试数据");
        
        // Mock服务响应
        when(exampleService.getById(1L)).thenReturn(Result.ok(vo));
        
        // 执行测试并验证
        mockMvc.perform(get("/api/v1/example/1")
                .contentType(MediaType.APPLICATION_JSON))
                .andDo(print())
                .andExpect(status().isOk())
                .andExpect(jsonPath("$.code").value(0))
                .andExpect(jsonPath("$.data.id").value(1))
                .andExpect(jsonPath("$.data.name").value("测试数据"));
    }
    
    @Test
    void testList() throws Exception {
        // 准备测试数据
        ExampleVO vo1 = new ExampleVO();
        vo1.setId(1L);
        vo1.setName("测试数据1");
        
        ExampleVO vo2 = new ExampleVO();
        vo2.setId(2L);
        vo2.setName("测试数据2");
        
        List<ExampleVO> list = Arrays.asList(vo1, vo2);
        
        // Mock服务响应
        when(exampleService.list(any())).thenReturn(Result.ok(list));
        
        // 执行测试并验证
        mockMvc.perform(get("/api/v1/example/list")
                .param("keyword", "test")
                .contentType(MediaType.APPLICATION_JSON))
                .andDo(print())
                .andExpect(status().isOk())
                .andExpect(jsonPath("$.code").value(0))
                .andExpect(jsonPath("$.data[0].id").value(1))
                .andExpect(jsonPath("$.data[0].name").value("测试数据1"))
                .andExpect(jsonPath("$.data[1].id").value(2))
                .andExpect(jsonPath("$.data[1].name").value("测试数据2"));
    }
    
    @Test
    void testCreate() throws Exception {
        // 准备测试数据
        ExampleReq req = new ExampleReq();
        req.setName("新数据");
        
        // Mock服务响应
        when(exampleService.create(any(ExampleReq.class))).thenReturn(Result.ok(true));
        
        // 执行测试并验证
        mockMvc.perform(post("/api/v1/example")
                .contentType(MediaType.APPLICATION_JSON)
                .content(objectMapper.writeValueAsString(req)))
                .andDo(print())
                .andExpect(status().isOk())
                .andExpect(jsonPath("$.code").value(0))
                .andExpect(jsonPath("$.data").value(true));
    }
    
    @Test
    void testCreateWithInvalidData() throws Exception {
        // 准备无效测试数据
        ExampleReq req = new ExampleReq();
        // 故意不设置必填字段
        
        // 执行测试并验证 - 应该返回验证错误
        mockMvc.perform(post("/api/v1/example")
                .contentType(MediaType.APPLICATION_JSON)
                .content(objectMapper.writeValueAsString(req)))
                .andDo(print())
                .andExpect(status().isBadRequest()); // 或其他适当的错误码
    }
}
```

## Service层测试模板

```java
package com.example.modules.user.service.impl;

import com.example.common.base.Result;
import com.example.modules.user.api.req.ExampleReq;
import com.example.modules.user.api.vo.ExampleVO;
import com.example.modules.user.entity.Example;
import com.example.modules.user.manager.ExampleManager;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;
import org.mockito.InjectMocks;
import org.mockito.Mock;
import org.mockito.MockitoAnnotations;

import static org.junit.jupiter.api.Assertions.assertEquals;
import static org.junit.jupiter.api.Assertions.assertTrue;
import static org.mockito.ArgumentMatchers.any;
import static org.mockito.Mockito.when;

/**
 * <p>
 * 服务层单元测试示例
 * </p>
 *
 * @author tester
 * @since 2023-06-01
 */
public class ExampleServiceImplTest {

    @Mock
    private ExampleManager exampleManager;

    @InjectMocks
    private ExampleServiceImpl exampleService;

    @BeforeEach
    void setUp() {
        MockitoAnnotations.openMocks(this);
    }

    @Test
    void testGetById() {
        // 准备测试数据
        Example entity = new Example();
        entity.setId(1L);
        entity.setName("测试数据");
        
        // Mock依赖响应
        when(exampleManager.getById(1L)).thenReturn(entity);
        
        // 执行测试
        Result<ExampleVO> result = exampleService.getById(1L);
        
        // 验证结果
        assertEquals(0, result.getCode());
        assertEquals(1L, result.getData().getId());
        assertEquals("测试数据", result.getData().getName());
    }
    
    @Test
    void testCreate() {
        // 准备测试数据
        ExampleReq req = new ExampleReq();
        req.setName("新数据");
        
        // Mock依赖响应
        when(exampleManager.create(any(Example.class))).thenReturn(true);
        
        // 执行测试
        Result<Boolean> result = exampleService.create(req);
        
        // 验证结果
        assertEquals(0, result.getCode());
        assertTrue(result.getData());
    }
}
```

## Manager层测试模板

```java
package com.example.modules.user.manager.impl;

import com.baomidou.mybatisplus.core.conditions.query.LambdaQueryWrapper;
import com.example.modules.user.dao.ExampleDao;
import com.example.modules.user.entity.Example;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;
import org.mockito.InjectMocks;
import org.mockito.Mock;
import org.mockito.MockitoAnnotations;

import java.util.Arrays;
import java.util.List;

import static org.junit.jupiter.api.Assertions.assertEquals;
import static org.junit.jupiter.api.Assertions.assertTrue;
import static org.mockito.ArgumentMatchers.any;
import static org.mockito.ArgumentMatchers.eq;
import static org.mockito.Mockito.when;

/**
 * <p>
 * Manager层单元测试示例
 * </p>
 *
 * @author tester
 * @since 2023-06-01
 */
public class ExampleManagerImplTest {
    
    @Mock
    private ExampleDao exampleDao;
    
    @InjectMocks
    private ExampleManagerImpl exampleManager;
    
    @BeforeEach
    void setUp() {
        MockitoAnnotations.openMocks(this);
    }
    
    @Test
    void testGetById() {
        // 准备测试数据
        Example entity = new Example();
        entity.setId(1L);
        
        // Mock依赖响应
        when(exampleDao.selectById(1L)).thenReturn(entity);
        
        // 执行测试
        Example result = exampleManager.getById(1L);
        
        // 验证结果
        assertEquals(1L, result.getId());
    }
    
    @Test
    void testListByCondition() {
        // 准备测试数据
        Example entity1 = new Example();
        entity1.setId(1L);
        Example entity2 = new Example();
        entity2.setId(2L);
        List<Example> list = Arrays.asList(entity1, entity2);
        
        // Mock依赖响应
        when(exampleDao.selectList(any(LambdaQueryWrapper.class))).thenReturn(list);
        
        // 执行测试
        List<Example> result = exampleManager.listByCondition("some_condition");
        
        // 验证结果
        assertEquals(2, result.size());
    }
    
    @Test
    void testCreate() {
        // 准备测试数据
        Example newEntity = new Example();
        newEntity.setName("新实体");
        
        // Mock依赖响应
        when(exampleDao.insert(any(Example.class))).thenReturn(1);
        
        // 执行测试
        boolean success = exampleManager.create(newEntity);
        
        // 验证结果
        assertTrue(success);
    }
}
```

## DAO层测试模板

```java
package com.example.modules.user.dao;

import com.baomidou.mybatisplus.core.conditions.query.LambdaQueryWrapper;
import com.example.modules.user.entity.Example;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.autoconfigure.orm.jpa.DataJpaTest;
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.test.context.junit.jupiter.SpringExtension;
import org.springframework.transaction.annotation.Transactional;

import java.util.List;

import static org.junit.jupiter.api.Assertions.assertEquals;
import static org.junit.jupiter.api.Assertions.assertNotNull;

/**
 * <p>
 * DAO层集成测试示例
 * </p>
 *
 * @author tester
 * @since 2023-06-01
 */
@SpringBootTest
@Transactional
public class ExampleDaoTest {

    @Autowired
    private ExampleDao exampleDao;

    @Test
    void testInsertAndSelect() {
        // 准备测试数据
        Example entity = new Example();
        entity.setName("测试DAO");
        
        // 执行插入
        int result = exampleDao.insert(entity);
        assertEquals(1, result);
        assertNotNull(entity.getId());
        
        // 执行查询
        Example selected = exampleDao.selectById(entity.getId());
        assertNotNull(selected);
        assertEquals("测试DAO", selected.getName());
    }
    
    @Test
    void testSelectByCondition() {
        // 准备测试数据
        Example entity1 = new Example();
        entity1.setName("条件测试1");
        entity1.setStatus(1);
        exampleDao.insert(entity1);
        
        Example entity2 = new Example();
        entity2.setName("条件测试2");
        entity2.setStatus(1);
        exampleDao.insert(entity2);
        
        // 执行查询
        LambdaQueryWrapper<Example> wrapper = new LambdaQueryWrapper<>();
        wrapper.eq(Example::getStatus, 1);
        List<Example> list = exampleDao.selectList(wrapper);
        
        // 验证结果
        assertEquals(2, list.size());
    }
}
```