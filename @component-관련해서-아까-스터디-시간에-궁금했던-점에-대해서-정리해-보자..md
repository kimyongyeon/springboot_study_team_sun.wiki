찾아보니 기본은 싱글톤이로 bean에 등록 된다고 합니다.
만약 싱글톤을 무시할려면 아래와 같이 @Scope를 쓰면
된다고 하니 한번 해봅시다. 

@Component
@Scope("prototype")   // 생략하면 싱글톤
public class Test {
       .....
}

아래는 컴포넌트에 관련한 설명...

@Component

패키지: org.springframework.stereotype

버전: spring 2.5

설정 위치: 클래스 선언부 앞

<context:component-scan> 태그를 설정파일에 추가하면 해당 어노테이션이 적용된 클래스를 빈으로 등록하게 된다. 범위는 디폴트로 singleton이며 @Scope를 사용하여 지정할 수 있다.

사용하려면 XML 설정파일에 <context:component-scan>을 정의하고 적용할 기본  패키지를 base-package 속성으로 등록한다.

context:annotation-config 태그는 어노테이션과 관련해서 다음의 BeanPostProcessor를 함께 등록 한다.

@Required(RequiedAnnotationBeanPostProcessor)
@Autowired(AutowiredAnnotationBeanPostProcessor)
@Resource, @PostConstruct, @PreDestory(CommonAnnotationBeanPostProcessor)
@Configuration(ConfigurationClassPostProcessor)
그 외 Repository, Service, Controller 포함
예를 들어 다음처럼 설정하면:

<context:component-scan base-package="xxx"/>
cs
xxx 패키지 하위에 @Component로 선언된 클래스를 bean으로 자동 등록한다. bean의 이름은 해당 클래스명(첫글자는 소문자)이 사용된다.

<context:component-scan /> 요소에는 scoped-proxy 속성이 존재 한다. scoped-proxy는 <aop:scoped-poxy/>처럼 WebApplicationContext 에서만 유효하며 "session", "globalSession", "request" 이외의 scope는 무시 되며 아래의 3가지 값을 설정 할 수 있다.

no: proxy를 생성하지 않는다.(기본값)
interfaces: JDK Dynamic Proxy를 이용한 Proxy 생성
targetClass: 클래스에 대해 프록시를 생성(CGLIB를 이용한 Proxy 생성)