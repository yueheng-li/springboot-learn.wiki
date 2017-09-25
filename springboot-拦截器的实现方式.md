
## 定义一个类并且继承HandlerInterceptor
```java
package cn.learn.mutil.datasource.interceptor;

import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;

import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.web.method.HandlerMethod;
import org.springframework.web.servlet.HandlerInterceptor;
import org.springframework.web.servlet.ModelAndView;

import cn.learn.mutil.datasource.advice.GlobalDefaultExceptionHandler;

public class ResponseInterceptor implements HandlerInterceptor {
	private Logger log = LoggerFactory.getLogger(GlobalDefaultExceptionHandler.class);

	/**
	 * 处理器实际执行 之前 会被执行 preHandle 当方法返回 true时，处理器链会继续执行；若方法返回 false，
	 * DispatcherServlet即认为拦截器自身已经完成了对请求的处理（比如说，已经渲染了一个合适的视图），那么其余的拦截器以及执行链中的其他处理器就不会再被执行了。
	 */
	@Override
	public boolean preHandle(HttpServletRequest request, HttpServletResponse response, Object handler)
			throws Exception {
		log.info("ResponseInterceptor.preHandle Controller Name : " + ((HandlerMethod) handler).getBean().getClass().getName());
		return true;
	}

	/**
	 * 处理器执行 完毕 以后被执行
	 */
	@Override
	public void postHandle(HttpServletRequest request, HttpServletResponse response, Object handler,
			ModelAndView modelAndView) throws Exception {
		log.info("ResponseInterceptor.postHandle status : " + response.getStatus());
		// 500 erro的时候迁移到哪个画面
		// if (response.getStatus() == 500) {
		// modelAndView.setViewName("/errorpage/500");

		// 404 erro的时候迁移到哪个画面
		// } else if (response.getStatus() == 404) {
		// modelAndView.setViewName("errorpage/404");
		// }
	}

	/**
	 * 整个请求处理完成 之后被执行。
	 */
	@Override
	public void afterCompletion(HttpServletRequest request, HttpServletResponse response, Object handler, Exception ex)
			throws Exception {
	}
}


package cn.learn.mutil.datasource.config;

import java.io.IOException;

import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.web.multipart.commons.CommonsMultipartResolver;
import org.springframework.web.servlet.config.annotation.EnableWebMvc;
import org.springframework.web.servlet.config.annotation.InterceptorRegistry;
import org.springframework.web.servlet.config.annotation.ResourceHandlerRegistry;
import org.springframework.web.servlet.config.annotation.ViewControllerRegistry;
import org.springframework.web.servlet.config.annotation.WebMvcConfigurerAdapter;

import com.auto.myte.common.interceptor.AuthSessionInterceptor;
import com.auto.myte.common.interceptor.ErrorInterceptor;

@EnableWebMvc
@Configuration
public class WebConfig extends WebMvcConfigurerAdapter {

	@Override
	public void addInterceptors(InterceptorRegistry registry) {
		// addPathPatterns ルート追加
		registry.addInterceptor(new ResponseInterceptor()).addPathPatterns("/**");
		super.addInterceptors(registry);
	}


}

```