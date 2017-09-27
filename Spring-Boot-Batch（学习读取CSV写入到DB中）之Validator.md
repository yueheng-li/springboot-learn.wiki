## 对读取的内容自定义校验
```java
package cn.learn.spring.batch.processor.validator;

import org.slf4j.Logger;
import org.slf4j.LoggerFactory;


import org.springframework.batch.item.validator.ValidationException;
import org.springframework.batch.item.validator.Validator;
import org.springframework.beans.factory.InitializingBean;

public class PersonValidator<T> implements Validator<T>, InitializingBean{

    private static final Logger log = LoggerFactory.getLogger(PersonValidator.class);


    /** * 使用 JSR-303 的 Validator来校验我们的数据，在此处进行JSR-303的Validator的初始化 */
    @Override
    public void afterPropertiesSet() throws Exception {

    }

    @Override
    public void validate(T value) throws ValidationException {
    	log.info("validate..." + value.toString());
    	
//        // 使用Validator的validate方法校验数据

    }
}


@Configuration
@EnableBatchProcessing
public class CsvToDbJobConfiguation {
	/**
	 * 调用自定义的Processor，把String的内容Upper
	 * 
	 * @return
	 */
	@Bean
	public PersonItemProcessor processor() {
		PersonItemProcessor processor = new PersonItemProcessor(); // 1
		processor.setValidator(personValidator()); // 2
		return processor;
	}

	/**
	 * 自定义校验类
	 * @return
	 */
	@Bean
	public Validator<Person> personValidator() {
		return new PersonValidator<>();
	}
}
```