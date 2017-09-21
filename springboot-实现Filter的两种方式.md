# filter 2种实现方式
## filter1 使用注解标注过滤器
```
package cn.learn.mutil.datasource.filter;

import java.io.IOException;

import javax.servlet.Filter;
import javax.servlet.FilterChain;
import javax.servlet.FilterConfig;
import javax.servlet.ServletException;
import javax.servlet.ServletRequest;
import javax.servlet.ServletResponse;
import javax.servlet.annotation.WebFilter;

/**
 * 使用注解标注过滤器
 * @WebFilter将一个实现了javax.servlet.Filter接口的类定义为过滤器
 * 属性filterName声明过滤器的名称,可选
 * 属性urlPatterns指定要过滤的URL模式,也可使用属性value来声明.(指定要过滤的URL模式是必选属性)
 * @author chunhui.li
 *
 */
@WebFilter(filterName="testFilter",urlPatterns="/*")
public class TestFilter implements Filter{
	@Override
    public void init(FilterConfig config) throws ServletException {
        System.out.println("过滤器初始化");
    }
   
 
    @Override
    public void doFilter(ServletRequest request, ServletResponse response,
            FilterChain chain) throws IOException, ServletException {
        System.out.println("执行过滤操作");
        chain.doFilter(request, response);
    }
   
    @Override
    public void destroy() {
        System.out.println("过滤器销毁");
    }
}

```

## filter2 使用Bean添加的方式
```
package cn.learn.mutil.datasource.filter;

import java.io.IOException;

import javax.servlet.Filter;
import javax.servlet.FilterChain;
import javax.servlet.FilterConfig;
import javax.servlet.ServletException;
import javax.servlet.ServletRequest;
import javax.servlet.ServletResponse;

/**
 * @author chunhui.li
 *
 */
public class TestFilter2 implements Filter{
	@Override
    public void init(FilterConfig config) throws ServletException {
        System.out.println("过滤器初始化2");
    }
   
 
    @Override
    public void doFilter(ServletRequest request, ServletResponse response,
            FilterChain chain) throws IOException, ServletException {
        System.out.println("执行过滤操作2");
        chain.doFilter(request, response);
    }
   
    @Override
    public void destroy() {
        System.out.println("过滤器销毁2");
    }
}

package cn.learn.mutil.datasource.config;

import org.springframework.boot.web.servlet.FilterRegistrationBean;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.web.servlet.config.annotation.EnableWebMvc;
import org.springframework.web.servlet.config.annotation.WebMvcConfigurerAdapter;

import cn.learn.mutil.datasource.filter.TestFilter2;

@EnableWebMvc
@Configuration
public class WebConfig extends WebMvcConfigurerAdapter {


	/**
	 * filter 設定
	 * 
	 */
	 @Bean
	 public FilterRegistrationBean filterRegistration() {
		 FilterRegistrationBean registration = new FilterRegistrationBean();
		 registration.setFilter(new TestFilter2());
		 registration.addUrlPatterns("/*");
		 registration.addInitParameter("paramName", "paramValue");
		 registration.setName("testFilter2");
		 registration.setOrder(1);
		 return registration;
	 }

}

```