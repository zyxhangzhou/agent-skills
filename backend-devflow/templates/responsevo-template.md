/**
 * @filename ResponseDTO.java
 * @description
 * @version 1.0
 * @author developer
 */
package com.example.modules.common.vo;

import java.io.IOException;
import java.io.PrintWriter;

import javax.servlet.http.HttpServletResponse;

import org.apache.commons.lang3.StringUtils;
import org.springframework.http.HttpStatus;

import com.fasterxml.jackson.annotation.JsonInclude;
import com.fasterxml.jackson.annotation.JsonInclude.Include;

import lombok.AllArgsConstructor;
import lombok.Data;
import lombok.ToString;
import com.example.commons.javautils.util.JsonUtil;
import com.example.modules.common.constant.Constant;
import com.example.modules.common.stereotype.ErrorCode;

/**
 * @author developer
 * @type ResponseVO
 * @description 标准响应结构
 */
@Data
@ToString
public class ResponseVO<T> {
    
    protected static final String SUCCESS = "success";

    protected static final String ERROR = "error";
    
    /**
     * 状态码，与 http 状态码相同，用于确定基本的响应状态
     */
    private int code;
    
    /**
     * 响应结果，由业务决定，成功返回success，失败返回error
     */
    private String status;
    
    /**
     * 请求ID，每次请求生成的唯一的 UUID，仅可用于排查、调试，不应该和业务挂上钩
     */
    @JsonInclude(Include.NON_NULL)
    private String requestId;
    
    /**
     * 失败响应的错误信息，成功则为空
     */
    @JsonInclude(Include.NON_NULL)
    private Error error;
    
    /**
     * 成功响应的数据
     */
    private T data;

    /**
     * 数据是否加密
     */
    @JsonInclude(Include.NON_NULL)
    private Boolean encryption;
    
    /**
     * @author developer
     * @type Error
     * @description
     */
    @AllArgsConstructor
    @Data
    public static final class Error {
        /**
         * 错误代码，用于确定具体的错误原因 see ErrorCode
         */
        private int code;
        
        /**
         * 错误描述，与 error.code 对应
         */
        private String desc;
        
        // 默认构造方法， 反序列化用
        Error() {}
        
        /**
         * @param errorCode
         * @return
         * @description
         * @author developer
         */
        public static Error get(final ErrorCode errorCode) {
            return new Error(errorCode.getCode(), errorCode.getDesc());
        }
        
        public static Builder builder() {
        	return new Builder();
        }
        
        @Data
        public static final class Builder {
            private int code;
            
            private String desc;
            
            public Builder code(final int code) {
            	this.code = code;
            	return this;
            }
            
            public Builder desc(final String desc) {
            	this.desc = desc;
            	return this;
            }
            
            public Error build() {
            	return new Error(code, desc);
            }
            
        }
    }
    
    /**
     * @param <T>
     * @return
     * @description 成功响应
     * @author developer
     */
    public static final <T> ResponseVO<T> success() {
        final ResponseVO<T> result = new ResponseVO<>();
        result.setStatus(SUCCESS);
        result.setCode(HttpStatus.OK.value());
        
        return result;
    }
    
    /**
     * @param <T>
     * @param data
     * @return
     * @description 成功响应
     * @author developer
     */
    public static final <T> ResponseVO<T> success(final T data) {
        final ResponseVO<T> result = new ResponseVO<>();
        result.setStatus(SUCCESS);
        result.setCode(HttpStatus.OK.value());
        result.setData(data);
        
        return result;
    }
    
    /**
     * @param <T>
     * @param requestId
     * @param data
     * @return
     * @description 成功响应
     * @author developer
     */
    public static final <T> ResponseVO<T> success(final String requestId, final T data) {
        final ResponseVO<T> result = new ResponseVO<>();
        result.setRequestId(requestId);
        result.setStatus(SUCCESS);
        result.setCode(HttpStatus.OK.value());
        result.setData(data);
        
        return result;
    }
    
    /**
     * @param <T>
     * @param requestId 请求ID
     * @param code
     * @param error
     * @return
     * @description 失败响应
     * @author developer
     */
    public static <T> ResponseVO<T> failure(final String requestId, final int code, final Error error) {
        final ResponseVO<T> result = new ResponseVO<>();
        result.setRequestId(requestId);
        result.setCode(code);
        result.setStatus(ERROR);
        result.setError(error);
        
        return result;
    }
    
    /**
     * @param <T>
     * @param requestId 请求ID
     * @param error
     * @return
     * @description 失败响应
     * @author developer
     */
    public static <T> ResponseVO<T> failure(final String requestId, final Error error) {
        final ResponseVO<T> result = new ResponseVO<>();
        result.setRequestId(requestId);
        result.setCode(HttpStatus.BAD_REQUEST.value());
        result.setStatus(ERROR);
        result.setError(error);
        
        return result;
    }

    /**
     * @param <T>
     * @param error
     * @return
     * @description 失败响应
     * @author developer
     */
    public static final <T> ResponseVO<T> failure(final Error error) {
        final ResponseVO<T> result = new ResponseVO<>();
        result.setCode(HttpStatus.BAD_REQUEST.value());
        result.setStatus(ERROR);
        result.setError(error);

        return result;
    }

    /**
     * @description 失败响应
     * @author developer
     */
    public static final <T> ResponseVO<T> failure(final Error error, HttpStatus status) {
        final ResponseVO<T> result = new ResponseVO<>();
        result.setCode(status.value());
        result.setStatus(ERROR);
        result.setError(error);

        return result;
    }

    /**
     * @description 异常响应
     * @author developer
     */
    public static <T> ResponseVO<T> exceptionFailure(final ErrorCode errorCode) {
        final ResponseVO<T> result = new ResponseVO<>();
        result.setCode(errorCode.getType());
        result.setStatus(ERROR);
        result.setError(Error.get(errorCode));

        return result;
    }

    /**
     *
     * @description 判断响应是否成功
     * @return
     * @author developer
     */
    public boolean isSuccess() {
        return StringUtils.equalsIgnoreCase(status, SUCCESS);
    }
    
    /**
     * 
     * @description 判断响应是否失败
     * @return
     * @author developer
     */
    public boolean isFailure() {
        return !isSuccess();
    }

    /**
     *
     * @description json 响应
     * @param response
     * @param data
     * @author developer
     */
    public static final void responseJson(final HttpServletResponse response, final Object data) {
        response.setCharacterEncoding(Constant.CHARTSET_UTF8);
        response.setContentType(Constant.CONTENT_TYPE_JSON_UTF8);
        try (PrintWriter writer = response.getWriter()) {
            writer.print(JsonUtil.toJson(data));
        } catch (IOException e) {
            e.printStackTrace();
        }
    }
} 