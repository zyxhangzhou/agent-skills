# SpringBoot 实体层模板

## 实体类（Entity）

```java
package com.example.modules.服务名.entity;

import com.baomidou.mybatisplus.annotation.TableName;
import com.baomidou.mybatisplus.annotation.IdType;
import com.baomidou.mybatisplus.annotation.TableId;
import java.time.LocalDateTime;
import com.baomidou.mybatisplus.annotation.TableField;
import com.example.modules.common.entity.DynamicTableEntity;
import lombok.Data;
import lombok.EqualsAndHashCode;
import lombok.experimental.Accessors;

/**
 * <p>
 * 实体类描述
 * </p>
 *
 * @author developer
 * @since 2023-01-01
 */
@Data
@EqualsAndHashCode(callSuper = true)
@Accessors(chain = true)
@TableName("`表名`")
public class 实体类名称 extends DynamicTableEntity {

    private static final long serialVersionUID = 1L;

    /**
     * 主键ID（根据实际情况可能是自增ID或字符串ID）
     */
    @TableId(value = "id", type = IdType.AUTO)
    private Long id;

    /**
     * 字段1
     */
    @TableField("字段1")
    private String field1;

    /**
     * 字段2
     */
    @TableField("字段2")
    private Integer field2;

    /**
     * 创建时间
     */
    @TableField("created_time")
    private LocalDateTime createdTime;

    /**
     * 更新时间
     */
    @TableField("last_modified")
    private LocalDateTime lastModified;

    // 这里定义了表中的字段常量，方便在查询中使用
    public static final String ID = "id";
    public static final String FIELD1 = "字段1";
    public static final String FIELD2 = "字段2";
    public static final String CREATED_TIME = "created_time";
    public static final String LAST_MODIFIED = "last_modified";
    
    /**
     * 构造动态表名（如果需要）
     * @param dynamicTableName 动态表名
     * @return 实体对象
     */
    public static final 实体类名称 dynamicTable(final String dynamicTableName) {
        final 实体类名称 entity = new 实体类名称();
        entity.setDynamicTableName(dynamicTableName);
        return entity;
    }
}
```

## 枚举类（Enum）

```java
package com.example.modules.服务名.api.stereotype;

/**
 * 枚举描述
 * 
 * @author developer
 * @since 2023-01-01
 */
public enum 枚举类名称 {
    
    VALUE1("1", "值1描述"),
    VALUE2("2", "值2描述"),
    VALUE3("3", "值3描述");
    
    private final String code;
    private final String desc;
    
    枚举类名称(String code, String desc) {
        this.code = code;
        this.desc = desc;
    }
    
    public String getCode() {
        return code;
    }
    
    public String getDesc() {
        return desc;
    }
    
    /**
     * 根据code获取枚举实例
     * @param code 枚举代码
     * @return 枚举实例
     */
    public static 枚举类名称 getInstance(String code) {
        for (枚举类名称 item : values()) {
            if (item.getCode().equals(code)) {
                return item;
            }
        }
        return null;
    }
}
```

## DTO类（Data Transfer Object）

```java
package com.example.modules.服务名.dto;

import lombok.Data;
import java.time.LocalDateTime;
import javax.validation.constraints.NotBlank;
import javax.validation.constraints.NotNull;
import javax.validation.constraints.Size;

/**
 * <p>
 * DTO描述
 * </p>
 *
 * @author developer
 * @since 2023-01-01
 */
@Data
public class 名称DTO {
    
    /**
     * ID
     */
    private Long id;
    
    /**
     * 必填字段示例
     */
    @NotBlank(message = "字段1不能为空")
    @Size(max = 50, message = "字段1长度不能超过50")
    private String field1;
    
    /**
     * 数值类型字段示例
     */
    @NotNull(message = "字段2不能为空")
    private Integer field2;
    
    /**
     * 创建时间
     */
    private LocalDateTime createdTime;
}
```

## VO类（View Object）

```java
package com.example.modules.服务名.api.vo;

import lombok.Data;
import java.time.LocalDateTime;
import java.io.Serializable;

/**
 * <p>
 * VO描述
 * </p>
 *
 * @author developer
 * @since 2023-01-01
 */
@Data
public class 名称VO implements Serializable {
    
    private static final long serialVersionUID = 1L;
    
    /**
     * ID
     */
    private Long id;
    
    /**
     * 字段1
     */
    private String field1;
    
    /**
     * 字段2
     */
    private Integer field2;
    
    /**
     * 创建时间
     */
    private LocalDateTime createdTime;
}
``` 