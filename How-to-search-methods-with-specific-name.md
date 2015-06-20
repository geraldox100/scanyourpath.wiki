    Scanner scan = new Scanner();


    Set<Class<?>> classes = scan.allClasses(havingMethodWithName("Class")).anyWhere();

or

    Set<Class<?>> classes = scan.allClasses(havingMethodNameStartingWith("Class")).anyWhere();

or

    Set<Class<?>> classes = scan.allClasses(havingMethodNameEndingWith("Class")).anyWhere();
