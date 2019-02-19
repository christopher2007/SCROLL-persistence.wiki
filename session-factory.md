Verschiedene Ansätze:

## aus `hibernate.cfg.xml` erzeugen

    val sessionFactory = new Configuration().configure().addPackage("scroll.persistence.Model")
    return sessionFactory.buildSessionFactory

## Packages automatisch scannen

    //val classes = EntityScanner.scanPackages("my.com.entities", "my.com.other.entities").result
    val classes = EntityScanner.scanPackages("scroll.persistence.Models").result
    val metadataSources = new MetadataSources
    for (annotatedClass <- classes.asScala) {
        metadataSources.addAnnotatedClass(annotatedClass)
        System.out.println(annotatedClass);
    }
    val sessionFactory = metadataSources.buildMetadata
    return sessionFactory.buildSessionFactory

## Teilkonfiguration

    val prop = new Properties()
    prop.setProperty("hibernate.connection.driver_class", "com.mysql.cj.jdbc.Driver")
    prop.setProperty("hibernate.connection.url", "jdbc:mysql://localhost:3306/scroll?serverTimezone=UTC")
    prop.setProperty("hibernate.connection.username", "scroll")
    prop.setProperty("hibernate.connection.password", "geheim")
    prop.setProperty("dialect", "org.hibernate.dialect.MySQLDialect")
    val sessionFactory = new Configuration()
        .addPackage("scroll.persistence.Model")
        .addProperties(prop)
    return sessionFactory.buildSessionFactory

## Vollkonfiguration

    val prop = new Properties()
    prop.setProperty("hibernate.connection.driver_class", "com.mysql.cj.jdbc.Driver")
    prop.setProperty("hibernate.connection.url", "jdbc:mysql://localhost:3306/scroll?serverTimezone=UTC")
    prop.setProperty("hibernate.connection.username", "scroll")
    prop.setProperty("hibernate.connection.password", "geheim100")
    //prop.setProperty("hibernate.connection.pool_size", "1")
    prop.setProperty("hibernate.dialect", "org.hibernate.dialect.MySQL5InnoDBDialect")
    prop.setProperty("hibernate.show_sql", "true")
    prop.setProperty("hibernate.hbm2ddl.auto", "create")
    val sessionFactory = new Configuration()
        //.addPackage("scroll.persistence.Model")
        .addProperties(prop)
    //val classes: List[Class[_]] = EntityScanner.scanPackages("scroll.persistence.Models").result
    for (annotatedClass <- classes) {
        println(annotatedClass.toString)
        sessionFactory.addAnnotatedClass(annotatedClass)
    }
    return sessionFactory.buildSessionFactory