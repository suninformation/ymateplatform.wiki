# MVC模块使用详解 #

## MVC模块初始化 ##

    WebMvcConfig _config = new WebMvcConfig(new WebEventHandler(), new WebPluginExtraParser(), 
            new WebErrorHandler(), "zh_CN", true, "UTF-8", "",  new HashMap<String, String>(), new String[] { "", "" });
    //
    _config.setRestfulModel(true);
    _config.setConventionModel(true));
    //
    WebMVC.initialize(_config);

## 配置web.xml ##

    <?xml version="1.0" encoding="UTF-8"?>
    <web-app xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" 
            xmlns="http://java.sun.com/xml/ns/javaee" 
            xmlns:web="http://java.sun.com/xml/ns/javaee/web-app_2_5.xsd" 
            xsi:schemaLocation="http://java.sun.com/xml/ns/javaee http://java.sun.com/xml/ns/javaee/web-app_2_5.xsd" 
            id="WebApp_ID" version="2.5">

        <display-name>ymateweb-base</display-name>
        <listener>
            <listener-class>net.ymate.platform.mvc.web.WebMvcEventListener</listener-class>
        </listener>
        <filter>
            <filter-name>ymatemvc</filter-name>
            <filter-class>net.ymate.platform.mvc.web.DispatcherFilter</filter-class>
            <init-param>
                <param-name>methodParam</param-name>
                <param-value></param-value>
            </init-param>
            <init-param>
                <param-name>ignore</param-name>
                <param-value>^.+\.(jsp|png|gif|jpg|js|css|jspx|jpeg|swf|ico|html)$</param-value>
            </init-param>
            <init-param>
                <param-name>prefix</param-name>
                <param-value></param-value>
            </init-param>
        </filter>

        <filter-mapping>
            <filter-name>ymatemvc</filter-name>
            <url-pattern>/*</url-pattern>
            <dispatcher>REQUEST</dispatcher>
            <dispatcher>FORWARD</dispatcher>
        </filter-mapping>

        <!-- 或者采用Servlet方式，与Filter区别是Servlet方式不支持ignore参数配置，如下:
        <servlet>
            <servlet-name>WebMVC</servlet-name>
            <servlet-class>net.ymate.platform.mvc.web.DispatcherServlet</servlet-class>
            <init-param>
                <param-name>prefix</param-name>
                <param-value>/service</param-value>
            </init-param>
        </servlet>
        <servlet-mapping>
            <servlet-name>WebMVC</servlet-name>
            <url-pattern>/service/*</url-pattern>
        </servlet-mapping>
        -->

        <welcome-file-list>
            <welcome-file>index.html</welcome-file>
            <welcome-file>index.jsp</welcome-file>
        </welcome-file-list>
    </web-app>

## 异常处理 ##

    public class WebErrorHandler implements IWebErrorHandler {
    
        public IView onValidation(Set<ValidateResult> requestMapping) {
            return null;
        }
        
        public void onError(Throwable e) {
            super.onError(e);
        }
        
        public IView onConvention(String requestMapping) {
            return super.onConvention(requestMapping);
        }
    
    }

## 事件监听 ##

    public class WebEventHandler implements IWebEventHandler {
    
        public void onDestroyed() {
            super.onDestroyed();
        }
        
        public void onInitialized() {
            super.onInitialized();
        }
        
        public void onRequestDestroyed(ServletRequestEvent event) {
            super.onRequestDestroyed(event);
        }
        
        public void onRequestInitialized(ServletRequestEvent event) {
            super.onRequestInitialized(event);
        }
        
        public void onSessionCreated(HttpSessionEvent event) {
            super.onSessionCreated(event);
        }
        
        public void onSessionDestroyed(HttpSessionEvent event) {
            super.onSessionDestroyed(event);
        }
        
        public void onShutdown(ServletContextEvent event) {
            super.onShutdown(event);
        }
        
        public void onStartup(ServletContextEvent event) {
            super.onStartup(event);
        }
    
    }

## 控制器 ##

    @Controller
    @RequestMapping("/system/app")
    public class SystemAppController {
    
        @RequestMapping("/list")
        @RequestMethod({ HttpMethod.POST, HttpMethod.GET })
        public IView list(@RequestParam String pid, @RequestParam String ptype) throws Exception {
            ......
            return new JspView();
        }
    
    }

## 请求参数绑定 ##

请求参数绑定是通过注解完成的，目前框架支持如下类型：

- @RequestParam：绑定Request参数；

        @RequestMapping("/valid")
        @RequestMethod
        public IView paramValidator(@RequestParam String name, @RequestParam int age) {
            return new TextView("你好，" + name + ", 你今年" + age + "岁了！");
        }

- @ModelBind：绑定一个实体类，处理类成员参数绑定；

        public class DemoVObject {
        
            @PathVariable
            private String name;
            
            @PathVariable
            private int age;
            
            public DemoVObject() {
            }
            
            public String getName() {
                return name;
            }
            
            public void setName(String name) {
                this.name = name;
            }
            
            public int getAge() {
                return age;
            }
            
            public void setAge(int age) {
                this.age = age;
            }
        
        }


        @RequestMapping("/validVO/{name}/{age}")
        @RequestMethod
        public IView paramValidator_VO(@RequestParam String sex, @ModelBind DemoVObject vo) {
            return new TextView("你好，" + vo.getName() + (sex.equals("男") ? "先生" : "小姐") + ", 你今年" + vo.getAge() + "岁了！");
        }

- @PathVariable：根根规则拆分URL路径，提取并绑定参数；

        @RequestMapping("/valid/{name}/{age}")
        @RequestMethod
        public IView paramValidator(@PathVariable String name, @PathVariable int age) {
            return new TextView("你好，" + name + ", 你今年" + age + "岁了！");
        }

- @CookieValue：绑定Cookies参数；
- @RequestHeader：绑定请求头参数；

## 视图 ##

目前框架支持如下类型视图：

- JspView：JSP视图；
- JsonView：JSON视图；
- BinaryView：二进制数据流视图；
- ForwardView：内部重定向（请求转发）视图；
- FreeMarkerView：FreeMarker视图；
- HttpStatusView：HTTP状态返回码视图；
- RedirectView：重定向视图；
- TextView：文本视图；

## 拦截器 ##

拦截器用于在请求方法执行前，可以阻止方法的继续执行，目前框架提供了两种拦截器：

- RequestMethodFilter：控制器请求方法拦截器；
- FileUploadFilter：文件上传拦截器；

可以通过实现IFilter接口自定义拦截器，实例代码如下：

    @Bean
    public class UserLoginFilter implements IFilter {
    
        public IView doFilter(RequestMeta meta, String params) throws Exception {
            if (WebContext.getRequest().getSession().isNew()) {
                return new JsonView("{ ret : false, code : 1001, msg : 'need login.'}");
            }
            return null;
        }

    }

在控制器方法上使用拦截器：

    @Controller
    @RequestMapping("/system/app")
    public class SystemAppController {
    
        @RequestMapping("/list")
        @RequestMethod({ HttpMethod.POST, HttpMethod.GET })
        @Filter(UserLoginFilter.class)
        public IView list(@RequestParam String pid, @RequestParam String ptype) throws Exception {
            ......
            return new JspView();
        }
    
    }

相同方法上声明多个拦截器：

    @FilterGroup({ @Filter(UserLoginFilter.class), @Filter(FileUploadFilter.class) })
    public IView list(@RequestParam String pid, @RequestParam String ptype) throws Exception {
        ......
        return new JspView();
    }

## 文件上传 ##

    @RequestMapping("/upload")
    @RequestMethod(HttpMethod.POST)
    @FileUpload
    public IView upload(@RequestParam IUploadFileWrapper file) throws Exception {
        System.out.println(file.getName());
        System.out.println(file.getPath());
        file.delete();
        return new JsonView("{ret : 0}");
    }