In system verilog covergroup is a user-defined type that encapsulates the specifications of coverage model. It must be instantiated for it to collect data. This is similar to a class, they can be defined once and instantiated multiple times at different places using `new` function.   
We generally use the sample function to trigger the coverage group explicitly. If we don't sample this cover group then functional coverage will term it as zero functions covered. 
   

Each covergroup specification can include,
* A clocking event that synchronizes the sampling of coverage points.  
* A set of coverage points.  
* Cross coverage between coverage points.  
* Optional formal arguments.   
* Coverage option.   

* **Syntax:-**    

               covergroup covergroup_name ;    
                  .....  
                endgroup     

### 1. Covergroup defined inside a module     
  
When we define a cover group inside a module it is easy to access data values and there is no need for instantiation and handle creatioin, instead we can use the covergroup_name to execute the respective coverpoints. In order to use cover group we need to create an object using `new` function.   
* **Syntax:**  

            module tb;  
              datatype var;  
   
               covergroup covergroup_name;  
                      label : coverpoint var;  
               endgroup   

              initial begin  
            covergroup_name = new();  
  
            endclass   




---------------------------------------------------------------------------------------------------------------------------------------------------------
### Covergroup defined inside a class   

A cover group inside a class can sample variables in that class as well as data values from embedded objects. If the covergroup is defined in a class, it is known as the embedded cover group. Embedded covergroup can be called outside the class with handle.covergroup_name , here handle is of the class object.  
  
* **Syntax:**  

          class class_name;  
               data_type var;  
   
               covergroup covergroup_instantiate;   
                    label: coverpoint var; 
               endgroup   
 
           endclass   











---------------------------------------------------------------------------------------------------------------------------------------------------------
### Covergroup defined outside class and module      

Cover group can be defined anywhere within the program, if we are defining covergroup outside module or class we need to instantiate it with a handle names and can be used anywhere inside program by creating an object to the specified handle using `new `function.  
 
In general,     

                     covergroup covergroup_name;  
                        label l: coverpoint var 1;    
                          ...      
                        label N: coverpoint var N;     
                        endgroup        
                      covergroup_name cg_inst = new();   


-------------------------------------------------------------------------------------------------------------------------------------------------------- 
### Triggering a cover group     

Cover groups are generally triggered by the test bench. It is mandatory to trigger cover group for calculating the percentage of the functions covered. Incase if we don't trigger the cover group the measure of functionality covered will be not not calculated and hence by default it will display as (0.00%) zero percent covered.     
General way to trigger the cover group explicitly inside the procedural code is by using `sample` function.  
      
There are two ways to trigger coverage collection in a cover group:       

**1.**  Triggering cover group at respective clock edge.  
* **Syntax :**
 
                    covergroup covergroup_name @(posedge clk) ; // samples coverpoint at posedge clk        
                          coverpoint var;  
                    endgroup    

When defining a covergroup, you need to give it a name and optionally provide a sampling event, which in this case is the positive edge of “clk” for var signal. In other words, when a valid instruction occurs, then sample the values on the var signals.  

**2.**  Mention the `event `at which the covergroup should be sampled.       

 The coverage event can use a @ to block on signals or events. coverage group can be triggered using "-> event_name" in the procedural code.    
  
* **Syntax :**   

                covergroup covergroup_name @ e; // e is an event name and can be triggered using ->e
                      label: coverpoint var;
                endgroup     

* The advantage of using an event over calling the sample method directly is that you may be able to use an existing event such as one triggered by an assertion.    
  






--------------------------------------------------------------------------------------------------------------------------------------------------------

### Conditional Coverage      
 
**1.** Use `iff` keyword to add condition to the coverpoint.   

The most common reason for doing so is to turn off coverage till the specified condition is satisfied so that stray triggers are ignored.     
 Example:    
      
                covergroup covergroup_name;  
                       coverpoint var iff (conditon) { //bins for var}  
                 endgroup      

`iff` is similar to if condition. Whenever the condition inside `iff` is true then only it enters into the bins and checks for the coverage. If the condition is not satisfied or false the bins are ignored and the entire cover point will have (0.00%)zero coverage.    

**2.** Use the `start `and `stop `functions to control individual instances of cover groups.  

                Covergroup_name cg_inst = new;   
                initial begin     
                     if(condtion)    
                        cg_inst.stop();     
                      else   
                        cg_inst.start();   
                 end   
In the above example if and else statements are used to explain `start` and `stop` functions. This functions can be called anywhere within the procedural code. In general stop and start functions are defined in handle.start() or handle.stop() manner.     


-------------------------------------------------------------------------------------------------------------------------------------------------------
### Cross Coverage   

Cross Coverage is specified between the cover points or variables. Cross coverage is specified using the cross construct.    
Expressions cannot be used directly in a cross; a coverage point must be explicitly defined first.
       
    

