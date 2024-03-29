### [netLoader](https://github.com/fateofdate/TB4hooky/tree/main/TB4hooky/netLoader)
> 负责远程导入和网络交互的组件集合
##### 基类
* ```class```  **BaseConnection**
>**Code source:**  [TB4hooky/netLoader/RemoteControl.py](https://github.com/fateofdate/TB4hooky/blob/main/TB4hooky/netLoader/RemoteControl.py)
> * **instance method** ```__init__()->None``` 
> 初始化方法，实现的时候需要重写方法可以初始化一些，有关远程调用的对象
> example
> ```python
> class ImplementBaseConnection(BaseConnection):
>      def __init__():
>          # 初始化基于http的session对象
>          self.session = requests.Session()
> 
>```
> *  **instance method** ```__enter__()->None```  
> BaseConnection 的子类实需要实现python ```context protocol``` 以确保IO流的正确运行，以及调用结束后的正确关闭.
>  
> * **instance method** ```__exit__(exc_type, exc_cal, *args, **kwargs)->None```  
> BaseConnection 的子类需要实现此方法，以将在 ```__init__```方法中存入的IO流对象正确的关闭.
>  
> * **instance method** ```get_remote_f(self, remote_addr: str, *args, **kwargs)->str```   
> BaseConnection的子类需要实现此方法，用于获取远程函数信息.
>  
> * **instance method** ```get_remote_package(self, remote_addr: str, *args, **kwargs)->str```
> BaseConnection的子类需要实现此方法，用于获取远程包信息.
