# YMP框架模块功能介绍 #

## 配置体系模块 ##
配置体系模块，是一套简单的结构化开发模式，目的是让开发流程统一和规范，提供模块化开发和集成部署能力的解决方案，其体系结构如下图所示：

    CONFIGURATION_HOME\     ---// (1)配置体系根路径
        |--bin\     ---// 各个模块的自动构建、启动脚本等可执行文件
        |--cfgs\        ---// 全局公共配置文件，供各个项目和模块使用
        |--classes\     ---// 全局公共类文件，模块启动时将被加载
        |--dist\        ---// 各模块构建完成后的相关jar包将被放置在这里
        |--lib\     ---// 全局公共jar包，模块启动时将被加载
        |--logs\        ---// 日志文件输出路径
        |--plugins\     ---// 插件路径
        |--projects\
        |   |--<project_xxx>        ---// (2)项目路径
        |   |   |--cfgs\        ---// 项目级公共配置文件，供各个模块使用
        |   |   |--classes\     ---// 项目级公共类文件，模块启动时将被加载
        |   |   |--lib\     ---// 项目级公共jar包，模块启动时将被加载
        |   |   |--logs\    ---// 项目级日志输出路径
        |   |   |--modules\
        |   |   |   |--<module_xxx>     ---// (3)模块路径
        |   |   |   |   |--cfgs\    ---// 模块级配置文件
        |   |   |   |   |--classes\     ---// 模块类文件
        |   |   |   |   |--lib\     ---// 模块jar包
        |   |   |   |   |--logs\    ---// 模块日志输出路径
        |   |   |   |   |--plugins\     ---// 模块插件路径
        |   |   |   |   |--<......>
        |   |   |   |--<......> ---// 其它模块路径
        |   |   |--plugins\ ---// 项目级插件路径
        |   |--<......>
        |--temp\    ---// 临时目录
        |--......

配置体系结构按优先级由低到高划分三层，即：全局->项目->模块，其特性如下：

 - 统一配置文件检索、加载，配置文件检索策略如下：
       1. 首先根据文件名称检索模块内是否存在配置文件，见上图(3)；
       2. 向上一级检索与之匹配的项目级公共配置，见上图(2)；
       3. 检索全局配置文件，若不存在则返回空，见上图(1)；
 - 模块间配置等资源共享：相同项目下各模块可以共用项目级公共配置、类和jar包等资源文件；
 - 配置文件类型可通过IConfigurationProvider进行扩展、支持缓存，避免重复加载；
 - 配置文件可自动填充到实现IConfiguration接口的配置对象，支持Annotation注解方式声明；
 - 集成模块的构建（编译）与分发、服务的启动与停止，以及清晰的资源文件分类结构可快速定位；

配置体系结构从开发角度解决了模块化开发流程和规范的统一、资源文件的生命周期管理；从维护角度解决了模块化集中式管理，将全部资源集成在整个体系中，其具备有效的资源重用和灵活的系统集成构建、部署和数据备份与迁移等特点；

## 日志模块 ##
基于Log4J开源日志框架实现，采用XML文件配置日志记录器，对日志记录器对象提供统一生命周期管理，开发过程可以在任意位置调用任日志记录器输出日志，实现系统与业务日志的分离，日志模块配置文件如下：

    <?xml version="1.0" encoding="UTF-8"?>
    <!DOCTYPE log4j:configuration SYSTEM "/org/apache/log4j/xmllog4j.dtd">
    <log4j:configuration xmlns:log4j="http://jakarta.apache.org/log4j/">

        <!-- Root日志记录器配置，适配框架及其它开源项目的日志内容输出 -->
    	<appender name="RootFileAppender" class="org.apache.log4j.DailyRollingFileAppender">
    		<param name="File" value="${LOGS_DIR}/logger-root.log" />
    		<param name="Append" value="true" />
    		<param name="DatePattern" value="'.'yyMMddHH" />
    		<layout class="org.apache.log4j.PatternLayout">
    			<param name="ConversionPattern" value="[%d{yyyy-MM-dd HH:mm:ss,SSS}] [%p] [%l] %x - %m%n" />
    		</layout>
    	</appender>
        <!-- 具体业务日志记录器配置 -->
    	<appender name="FileAppender" class="org.apache.log4j.DailyRollingFileAppender">
    		<param name="File" value="${LOGS_DIR}/logger-default.log" />
    		<param name="Append" value="true" />
    		<param name="DatePattern" value="'.'yyMMddHH" />
    		<layout class="org.apache.log4j.PatternLayout">
    			<param name="ConversionPattern" value="%m%n" />
    		</layout>
    	</appender>
        <!-- 日志记录器定义，可定义多个记录器 -->
    	<logger name="default">
    		<level value="debug" />
    		<appender-ref ref="FileAppender" />
    	</logger>
    
    	<!-- 根logger的设置-->  
        <root>
            <priority value ="debug"/>
            <appender-ref ref="RootFileAppender"/>
        </root>
    
    </log4j:configuration>

目前流行的日志框架有apache-commons-logging和Log4J等，为了统一日志文件的管理和适配各类第三方工具包日志输出，需要在类路径下提供commons-logging.properties配置文件，将commons-logging的日志记录器实现类设置成Log4J，文件内容如下：

    org.apache.commons.logging.Log=org.apache.commons.logging.impl.Log4JLogger

框架目前提供了两种日志记录器扩展实现，分别是：
 
   - DefaultLog4JLogger：标准日志记录器；
   - AsyncLog4JLogger：异步日志记录器，每个日志记录器均采用独立线程进行日志内容输出，避免日志输出阻塞业务代码执行，提高效率、降低I/O成本；

## 插件模块 ##
插件模块的设计目标是为了在接口开发模式下，可以将任务划分更细颗粒度，可以通过插件灵活变更接口实现；

由于插件采用独立的ClassLoader类加载器来管理私有jar包、类、资源文件等，所以插件之间的调用依赖业务接口；

插件工厂类负责分析、加载和初始化，插件是单例的，即所有可装载的插件在加载后被实例化并由插件工厂维护其生命周期；

插件有两种形式，主要区别是插件配置文件存放的方式不同：

 - 一种是配置文件存放在插件jar包文件根路径下，这类插件须与工程类路径下其它依赖包一起使用；
 - 另一种是配置文件存放在插件文件夹根目录下，这类插件可以放在工程路径以外，可以多模块共用插件，达到代码重用的效果；

插件配置必须命名为“ymate_plugin.xml”，样例如下：

    <?xml version="1.0" encoding="UTF-8"?>
    <plugin id="ymateweb.plugin.system"     (1)
    		name="系统管理"   (2)
    		alias=""  (3)
    		class="net.ymate.web.plugin.system.SystemWebPlugin"   (4)
    		author="suninformation"   (5)
    		email="suninformation@163.com"    (6)
    		version="1.0.0">  (7)
    
    	<automatic>true</automatic>    (8)
    
    	<disabled>false</disabled> (9)
    
    	<extra-part></extra-part>  (10)

    	<description></description>    (11)
    
    </plugin>

配置文件中各节点说明：

 - (1) 插件的唯一标识，必须项，由开发人员确定命名规则，在相同JVM进程中不可重复，否则相同ID的插件，后者将覆盖前者；
 - (2) 插件名称，无特殊要求，可根据需求自定义；
 - (3) 别名，此为附加属性，可根据需求自定义；
 - (4) 插件初始化类，此类需实现IPlugin接口，框架提供了AbstractPlugin抽象类，可直接继承；
 - (5) 插件作者名称，此为附加属性；
 - (6) 作者邮箱地址，此为附加属性；
 - (7) 插件版本，此为附加属性；
 - (8) 是否加载时自动启动运行，若设置为false，则插件将在首次被调用时进行启动和初始化；
 - (9) 是否禁用当前插件，禁用的插件在插件加载过程中被忽略；
 - (10) 插件扩展内容部分，为方便基于插件进行二次开发，特预留此项，可根据需求自定义其内容，同时需要提供实现了IPluginExtraParser接口的分析器来分析该部份配置信息；
 - (11) 插件描述文字内容

以上配置文件结构是框架默认提供的，框架提供了插件工厂接口（IPluginFactory）和插件配置文件分析接口（IPluginParser）的默认实现，可自行扩展上述接口；

## MVC模块 ##
MVC模块是一个基于模型、试图和控制器的抽象框架层，在抽象框架基础上分别面向Web应用开发（WebMVC）和面向独立服务程序（ServerMVC）开发提供了扩展支持，使两种应用场景均采用统一的开发模式，即通过简单的配置调整，两种场景的代码可以通用，从而达到降低学习、开发的成本，其具备以下功能特征：

MVC模块提供了、注册和，并与插件模块整合，

 - 支持控制器方法请求路由映射及拦截器、控制器的自动扫描、注册；
 - 支持自定义异常及事件处理；
 - 支持插件；
 - 标准MVC实现，结构清晰、配置简单，完全基于Annotation注解方式配置；
 - 支持零配置（Convention Model，无需编写控制器代码，直接匹配并执行视图）；
 - WebMVC支持多种视图技术，包括：HTML、JSP、JSON、Freemarker、Binary、HttpStatus、Redirect和Forward等；
 - WebMVC支持REST风格URL模式；
 - 支持请求参数与控制器方法绑定；
 - 支持请求参数有效性验证；
 - 支持控制器方法的请求拦截；


## 持久化模块 ##
持久化模块目前基于JDBC框架API进行轻量封装，针对关系型数据库（RDBMS）数据存取的一套简单解决方案，主要关注数据存取的效率、易用性和透明，其具备以下功能特征：

 - 封装JDBC 低级API，结构简单、便于开发、调试和维护；
 - 支持数据的批量更新，支持数据库存储过程的操作，支持标准化的结果集处理，预编译 SQL 语句处理；
 - 支持单数据表CRUD等方便操作，无需编写SQL 语句；
 - 支持结果集与值对象的自动装配，并可通过IResultSetHandler接口自定义装配规则；
 - 可动态配置数据源，支持通过JNDI 调用容器数据源及多数据源支持；
 - 通过IDataSourceAdapter接口可自定义数据源、连接池配置；
 - 支持常见数据库（如：Oracle、MySQL 、SQL Server等）的数据分页查询；
 - 支持DAO设计模式；
 - 支持编码方式自定义多表关联组合查询*；
 - 支持JDBC事务嵌套；

## 验证模块 ##
验证模块是参数有效性验证工具，对类方法的参数通过Annotation注解方式声明其验证规则，返回验证结果，并支持I18N，目前模块提供以下验证器：

 - RequriedValidator：非空参数验证器;
 - RegexValidator：正则表达式验证器;
 - EmailValidator：有效电子邮件验证器;
 - LengthValidator：字符串长度验证;
 - DateValidator：日期类型参数验证;
 - NumericValidator：数值类型参数验证;
 - CompareValidator：参数值比较验证;

通过实现IValidator接口或继承AbstractValidator类，可自定义验证器并注册到验证模块；

## 模块管理器 ##
模块管理器负责YMP框架各模块的加载、初始化工作，模块的加载顺序、参数配置等均由ymp-conf.properties文件统一配置，请阅读[框架初始化配置文件详细说明](YMP框架初始化配置文件详细说明)；

用户可以通过实现IModule接口，开发自定义模块，并将其添加到配置文件的模块加载列表中即可；