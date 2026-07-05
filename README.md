# concurrent-service-spring-starter
自研无注解式 Service 并发包装 Starter，无需自定义注解、无需 AOP 自动拦截，通过手动工厂包装原始 Service 生成动态代理对象；每次调用代理方法时会提交 1 个异步任务至内置线程池，多次循环调用可批量收集全部执行结果，适用于需要批量异步执行业务逻辑、统一汇总返回值的场景。
