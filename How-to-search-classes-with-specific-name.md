# How to search classes with specific name

    Scanner scan = new Scanner();
    Set<Class<?>> classes = scan.allClasses(namedWith("Class")).anyWhere();

or

    Set<Class<?>> classes = scan.allClasses(thatNameStartsWith("Class")).anyWhere();

or

    Set<Class<?>> classes = scan.allClasses(thatNameEndsWith("Class")).anyWhere();