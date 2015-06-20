# How to search classes with specific name

    Scanner scan = new Scanner();
    Set<Class<?>> classes = scan.allClasses(thatNameStartsWith("Class")).anyWhere();