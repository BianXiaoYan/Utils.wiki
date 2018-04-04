def dir = new File("/Users/Shared/Jenkins/Home/workspace/WebApp/app/src")
List<String> name = new ArrayList<>()

dir.eachDir{directory->
        if("main"!=directory.name&&"test"!=directory.name&&"androidTest"!=directory.name){

     
        def str= directory.name
        def first =str.substring(0,1).toUpperCase()
        str = first+str.substring(1,str.length())
        name.add(str)
        }

    }