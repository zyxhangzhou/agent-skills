/**
  * @filename Pager.java
  * @description
  * @version 1.0
  * @author developer
 */
package com.example.modules.common.vo;

import java.io.Serializable;
import java.util.Collections;
import java.util.List;
import java.util.Map;

import com.fasterxml.jackson.annotation.JsonInclude;
import com.fasterxml.jackson.annotation.JsonInclude.Include;

import lombok.Data;

/**
 * @type Pager
 * @description  分页器 (对外响应)
 * @author developer
 */
@Data
public final class Pager<T> implements Serializable{
    
    /**
     * 当前页数，第几页
     */
    private int pageNumber;
 
    /**
     * 分页大小
     */
    private int pageSize;
    
    /**
     * 总页数
     */
    private long totalPages;

    /**
     * 总记录数
     */
    private long totalItems;
    
    /**
     * 分页数据集合
     */
    private List<T>  contents = Collections.emptyList();
    
    /**
     * 扩展字段，不方便放在列表中的可以放在此结构中
     */
    @JsonInclude(Include.NON_NULL)
    private Map<String, Object> ext;
    
    /**
     *
     * @description
     * @param <T>
     * @param pageNumber
     * @param pageSize
     * @return
     * @author developer
     */
    public static final <T> Pager<T> instance(final int pageNumber, final int pageSize) {
        final Pager<T> result = new Pager<>();
        result.setPageNumber(pageNumber);
        result.setPageSize(pageSize);
        
        return result;
    }
    
	/**
	 * 
	 * @description 总页数
	 * @return
	 * @author developer
	 */
	public long getTotalPages() {
        if (getPageSize() <= 0) {
            return -1;
        } else if (getTotalItems() == 0) {
			totalPages = 0;
		} else if (getTotalItems() <= getPageSize()) { // 没有超过1页
			totalPages = 1;
		} else {
			totalPages = getTotalItems() / getPageSize();
			if (getTotalItems() % getPageSize() != 0) {
				// 还有下一页，加1
				totalPages += 1;
			}
		}
		
		return totalPages;
	}

    /**
     * 是否本次查询有内容（无内容无需进行数据库查询）
     */
    public boolean hasContents() {
        // 总页数大于等于当前查询页
        return getTotalPages() >= pageNumber;
    }

    /**
     * 是否本次查询无内容
     */
    public boolean noneContents() {
        // 总页数大于等于当前查询页
        return !hasContents();
    }
    
} 