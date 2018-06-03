

2018/6/1

about Spring Security

一款基于JavaEE企业级的软件安全服务，与spring框架构建的项目更融洽。其主要是“认证”与“授权”两个区域，“认证”是建立一个声明主体的过程；“授权”是指定一个主体是否被允许在你的应用程序执行其动作的过程。

Java Configuration

1.创建一个简单的Servlet Filter；

    import org.springframework.beans.factory.annotation.Autowired;
    
    import org.springframework.context.annotation.*;
    import org.springframework.security.config.annotation.authentication.builders.*;
    import org.springframework.security.config.annotation.web.configuration.*;
    
    @EnableWebSecurity
    public class WebSecurityConfig extends WebSecurityConfigurerAdapter {
    
    	@Bean
    	public UserDetailsService userDetailsService() throws Exception {
    		InMemoryUserDetailsManager manager = new InMemoryUserDetailsManager();
    		manager.createUser(User.withUsername("user").password("password").roles("USER").build());
    		return manager;
    	}
    }

其功能摘要：

- 对每个url进行验证；
- 生成一个登录表单；
- 用户名：user，密码：password；
- CSRF attack prevention 
  ession Fixation protection	

- HTTP Strict Transport Security for secure requests 
- X-Content-Type-Options integration 
- Cache Control (can be overridden later by your application to allow caching of your static resources) 
- X-XSS-Protection integration 
- X-Frame-Options integration to help prevent Clickjacking 

- Integrate with the following Servlet API methods
  - HttpServletRequest#getRemoteUser() 
  - HttpServletRequest.html#getUserPrincipal() 
  - HttpServletRequest.html#isUserInRole(java.lang.String) 
  - HttpServletRequest.html#login(java.lang.String, java.lang.String) 
  - HttpServletRequest.html#logout() 

2.AbstractSecurityWebApplicationInitializer

若未与spring搭配使用:

    import org.springframework.security.web.context.*;
    
    public class SecurityWebApplicationInitializer
    	extends AbstractSecurityWebApplicationInitializer {
    
    	public SecurityWebApplicationInitializer() {
    		super(WebSecurityConfig.class);
    	}
    }

- 自动为你的每一个url注册一个springSecurityFilterChain过滤器
- 添加一个ContextLoadListener 用来载入 WebSecurityConfig

与 Spring MVC一起使用:

使用已经存在的 ApplicationContext 注册Spring Security；

    public class MvcWebApplicationInitializer extends
    		AbstractAnnotationConfigDispatcherServletInitializer {
    
    	@Override
    	protected Class<?>[] getRootConfigClasses() {
    		return new Class[] { WebSecurityConfig.class };
    	}
    
    	// ... other overrides ...
    }

3.HttpSecurity

WebSecurityConfigurerAdapter在configure(HttpSecurity http)方法中提供了一个默认的配置；

    protected void configure(HttpSecurity http) throws Exception {
    	http
    		.authorizeRequests()
    			.anyRequest().authenticated()
    			.and()
    		.formLogin()
    			.and()
    		.httpBasic();
    }

上面的默认配置:

- 确保我们应用中的所有请求都需要用户被认证
- 允许用户进行基于表单的认证
- 允许用户使用HTTP基于验证进行认证

**java配置使用and()方法相当于XML标签的关闭

3.Java Configuration and Form Login

    protected void configure(HttpSecurity http) throws Exception {
    	http
    		.authorizeRequests()
    			.anyRequest().authenticated()
    			.and()
    		.formLogin()
    			.loginPage("/login") 
    			.permitAll();        
    }

  .loginPage("/login")	指定登录页的路径                                
  .permitAll();       	我们必须允许所有用户访问我们的登录页（例如为验证的用户），这个formLogin().permitAll()方法允许基于表单登录的所有的URL的所有用户的访问。

    <c:url value="/login" var="loginUrl"/>
    <form action="${loginUrl}" method="post">    ①   
    	<c:if test="${param.error != null}">       ② 
    		<p>
    			Invalid username and password.
    		</p>
    	</c:if>
    	<c:if test="${param.logout != null}">   ③    
    		<p>
    			You have been logged out.
    		</p>
    	</c:if>
    	<p>
    		<label for="username">Username</label>
    		<input type="text" id="username"   name="username"/>	④
    	</p>
    	<p>
    		<label for="password">Password</label>
    		<input type="password" id="password" name="password"/>	⑤
    	</p>
    	<input type="hidden"              ⑥          
    		name="${_csrf.parameterName}"
    		value="${_csrf.token}"/>
    	<button type="submit" class="btn">Log in</button>
    </form>

      	一个POST请求到/login用来验证用户                   
      	如果参数有error, 验证尝试失败                      
      	如果请求log.out存在，则user成功被                  
      	登录名参数必须被命名为username                     
      	密码参数必须被命名为password                      
      	We must Section 18.4.3, “Include the CSRF Token” To learn more read the Chapter 18, Cross Site Request Forgery (CSRF) section of the reference

2018/6/2

4.Authorize Requests

    protected void configure(HttpSecurity http) throws Exception {
    	http
    		.authorizeRequests()     ①                                                           
    			.antMatchers("/resources/**", "/signup", "/about").permitAll()     ②             
    			.antMatchers("/admin/**").hasRole("ADMIN")       ③                               
    			.antMatchers("/db/**").access("hasRole('ADMIN') and hasRole('DBA')")      ④    
    			.anyRequest().authenticated()          ⑤                                         
    			.and()
    		// ...
    		.formLogin();
    }

  ①   	http.authorizeRequests()方法有多个子节点，每个macher按照他们的声明顺序执行。
  ②   	我们指定任何用户都可以通过访问的多个URL模式。任何用户都可以访问URL以"/resources/", equals "/signup", 或者 "/about"开头的URL。
  ③   	以 "/admin/" 开头的URL只能由拥有 "ROLE_ADMIN"角色的用户访问。请注意我们使用 hasRole 方法，没有使用 "ROLE_" 前缀.
  ④   	任何以"/db/" 开头的URL需要用户同时具有 "ROLE_ADMIN" 和 "ROLE_DBA"。和上面一样我们的 hasRole 方法也没有使用 "ROLE_" 前缀.
  ⑤   	尚未匹配的任何URL要求用户进行身份验证                    

5 Handling Logouts

当使用WebSecurityConfigurerAdapter, 注销功能会自动应用。默认是访问URL/logout将注销登陆的用户：

- 使HTTP Session 无效
- 清楚所有已经配置的 RememberMe 认证
- 清除SecurityContextHolder
- 跳转到 /login?logout

    protected void configure(HttpSecurity http) throws Exception {
    	http
    		.logout()     ①                                                       
    			.logoutUrl("/my/logout")       ②                                          
    			.logoutSuccessUrl("/my/index")   ③                                        
    			.logoutSuccessHandler(logoutSuccessHandler)    ④                          
    			.invalidateHttpSession(true)       ⑤                                      
    			.addLogoutHandler(logoutHandler)    ⑥                                     
    			.deleteCookies(cookieNamesToClear)   ⑦                                    
    			.and()
    		...
    }

  ①   	提供注销支持，使用WebSecurityConfigurerAdapter会自动被应用。
  ②   	设置触发注销操作的URL (默认是/logout). 如果CSRF内启用（默认是启用的）的话这个请求的方式被限定为POST。 请查阅相关信息 JavaDoc相关信息.
  ③   	注销之后跳转的URL。默认是/login?logout。具体查看 the JavaDoc文档.
  ④   	让你设置定制的 LogoutSuccessHandler。如果指定了这个选项那么logoutSuccessUrl()的设置会被忽略。请查阅 JavaDoc文档.
  ⑤   	指定是否在注销时让HttpSession无效。 默认设置为 true。 在内部配置SecurityContextLogoutHandler选项。 请查阅 JavaDoc文档.
  ⑥   	添加一个LogoutHandler.默认SecurityContextLogoutHandler会被添加为最后一个LogoutHandler。
  ⑦   	允许指定在注销成功时将移除的cookie。这是一个现实的添加一个CookieClearingLogoutHandler的快捷方式。
