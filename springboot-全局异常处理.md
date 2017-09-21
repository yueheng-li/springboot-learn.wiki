# springboot 全局异常处理，并返回异常的堆信息。
```java
package cn.learn.mutil.datasource.advice;

import java.io.IOException;
import java.io.PrintWriter;
import java.io.StringWriter;
import java.util.HashMap;
import java.util.Map;

import javax.servlet.http.HttpServletResponse;

import org.apache.catalina.servlet4preview.http.HttpServletRequest;
import org.apache.commons.lang3.StringUtils;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.http.HttpStatus;
import org.springframework.http.MediaType;
import org.springframework.web.bind.annotation.ControllerAdvice;
import org.springframework.web.bind.annotation.ExceptionHandler;
import org.springframework.web.bind.annotation.ResponseBody;

import com.fasterxml.jackson.databind.ObjectMapper;
import com.fasterxml.jackson.databind.ObjectWriter;

/**
 * /**
 * 全局异常处理类 1.新建一个GlobalDefaultExceptionHandler类 2.添加注解@ControllerAdvice
 * 3.在class中添加一个方法 4.在方法上添加@ExceptionHandler拦截相应的异常信息 5.如果返回的是View --
 * 方法的返回值是ModelAndView 6.如果返回的是String或者是Json数据，那么需要在方法上添加@ResponseBody注解
 * @author chunhui.li
 *
 */
@ControllerAdvice
public class GlobalDefaultExceptionHandler {
	private Logger log = LoggerFactory.getLogger(GlobalDefaultExceptionHandler.class);
	
	@Value("${web.system.throwStacktrace}")
    private boolean throwStacktrace;
    private ObjectWriter converter = new ObjectMapper().writer();
	
	@ExceptionHandler(value = Exception.class)
	@ResponseBody
    public void defaultErrorHandler(HttpServletRequest req, HttpServletResponse resp, Exception e) throws Exception  {
		log.error("Request: " + req.getRequestURL() + " raised and error {}", e);
		serializeError(e, resp, HttpStatus.FORBIDDEN, req);

		// MocelAndView -- 介绍模板引擎
        // ModelAndView mv = new ModelAndView();
        // mv.setViewName(viewName);
        // return mv;
	}

    private void serializeError(Exception ex, HttpServletResponse response, HttpStatus status,
                                final HttpServletRequest req) throws IOException {
        log.error("Request: " + req.getRequestURL() + " raised and error {}", ex.toString());
        log.error("Error processing request",ex);
        Map<String, Object> error = new HashMap<>();

        if (StringUtils.isBlank(ex.getMessage())) {
            error.put("error","Unknown Error");
        } else {
            error.put("error", ex.getMessage());
            error.put("message",ex.getMessage());
        }

        if (throwStacktrace) {
            error.put("stacktrace", getStackTrace(ex));
        }
        response.setContentType(MediaType.APPLICATION_JSON_VALUE);
        response.setStatus(status.value());
        converter.writeValue(response.getOutputStream(), error);
    }

    public String getStackTrace(final Throwable throwable) {
        final StringWriter sw = new StringWriter();
        final PrintWriter pw = new PrintWriter(sw, true);
        throwable.printStackTrace(pw);
        return sw.getBuffer().toString();
    }


}

```