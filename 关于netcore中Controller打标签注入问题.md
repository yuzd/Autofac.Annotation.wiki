需要把controller的实例的生成也转交给autofac才行

具体可以可以看下文档： https://autofaccn.readthedocs.io/en/latest/integration/aspnetcore.html

在netcore3.0以下关键代码是：

services.AddMvc().AddControllersAsServices();
builder.Populate(services);

netcore3.0就按照上面的文档来