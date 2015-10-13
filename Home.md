Bem vindo ao multi-tenancy wiki!

Requisitos:

Eclipse 4.4 Luna com o Jboss Tools instalado ou o próprio JBoss Developer Studio ( Version: 9.0.0.GA )

Este projeto é baseado em Maven JBoss Central Java EE Web Project. Para reproduzir a criação do projeto: 
Help>JBoss Central and click the Java EE Web Project wizard.

O persistence.xml está configurado para utilizar o DataSource ( src/main/webapp/WEB-INF/multi-tenancy-ds.xml ) que já tem o módulo para H2 devidamente configurado no Wildfly. É possível executar com qualquer DB, basta antes configurar o módulo no Wildfly, o Driver e DataSource no standalone.xml.

Também é necessário configurar o arquivo hosts, no Linux este está em /etc/hosts, no Windows acredito que esteja em c:\windows\system32\drivers\etc. Abaixo conteúdo do meu /etc/hosts:

127.0.0.1	localhost.localdomain localhost **empresa1.localhost** **empresa2.localhost**

Depois de instalado o projeto e executado o mesmo poderá ser acessado através das duas urls:

http://empresa1.localhost:8080/multi-tenancy/
http://empresa2.localhost:8080/multi-tenancy/

Note-se que o que vai diferenciar os inquilinos (tenant) são as urls, mais especificamente **empresa1** e **empresa2**.

As principais configurações estão nos arquivos: BaseModel.java, BaseDAO.java, SelecionadorDeEmpresa.

Referências: 
Algaworks, Curso de JPA e Hibernate: acesso http://www.algaworks.com/aulas/593/multi-tenancy-com-schemas-diferentes/ em 13/10/2015.
Sysmagazine geek daily blog, Multitenancy through JPA+Hibernate: acesso http://sysmagazine.com/posts/113721/ em 13/10/2015.
Caelum blog, Exclusão lógica utilizando Hibernate: acesso http://blog.caelum.com.br/exclusao-logica-utilizando-hibernate/ em 13/10/2015.
Hibernate Manual, HIBERNATE - Hibernate Developer Guide: acesso http://docs.jboss.org/hibernate/orm/4.3/devguide/en-US/html/ch16.html em 13/10/2015.