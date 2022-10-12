In system verilog covergroup is a user-defined type, that encapsulates the specifications of the coverage model. It must be instantiated for it to collect data. This is similar to a class, they can be defined once and instantiated multiple times at different places using `new` function.   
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
**Example :**  

The below example shows declaration and execution of cover group.    
  
              covergroup cgrp;
                  c1: coverpoint a;  
                  c2: coverpoint b;  
                endgroup  
              cgrp cg =new();  

              initial begin
             repeat (5)begin
              a=$random();
              b=$random();
              cg.sample();      
              $display("a=%d ; b=%d ; coverage = %.2f",a,b,cg.get_inst_coverage());    

A cover group is created and 'cgrp' is the instance given to the covergroup. c1 and c2 are the labels given to the cover points, and a and b are the variables declared. A handle is created for covergroup with a user-defined name 'cg'. Using handle name an object is created using the `new` function. a and b variables are randomized to have different values for 5 iterations and during this randomization, the cover group is triggered using the `sample` function, and functional coverage is displayed using the `handle.get_inst_coverage()` function.  


Below figure shows the output of a simple coverage group.   



![cvrgp](https://user-images.githubusercontent.com/113417083/194684314-4fb1ab71-7450-434d-8676-39fd4fd892fa.png)








* During the first iteration a=0 and b=1, at this iteration cover points c1 and c2 coverages are calculated separately. The average of c1 and c2 is the instance coverage percentage. Here a and b can have four values that are from 0-3, out of 4 values only value 0 is assigned for 'a' variable , therefore the percentage is (1/4)*100 = 25%. Similarly, for b variable value 1 is assigned, so the coverage percentage is (1/4)*100 = 25%. Now, the average of c1 and c2 is (25+25)/2 = 25%.   
  
* During second iteration: a=1 and b=3 ; at this point two values out of four are assigned to variable 'a' hence the coverage percentage is (2/4)*100 = 50% . Similarly for 'b' variable coverage percentage is 50%. Now the average of cover points c1 and c2 are (50+50)/2 = 50%.   

* During the third iteration: a=1 and b=1, at this point 'a' value is repeating with value 1. But this value 1 is already covered in the execution during 2nd iteration hence 'a' has covered only 2 values out of 4, hence its coverage is (2/4)*100 = 50%. Similarly for variable 'b', value 1 is covered during 1st iteration, so 2 values are assigned out of 4, hence coverage is (2/4)*100 = 50%. Now average of c1 and c2 is (50+50)/2 = 50%.   

* During fourth iteration a=1 and b=2; at this point variable 'a' has covered 2 values but variable 'b' has covered 3 values out of 4. Hence, coverage for c1 = 50% and c2 = 75%. Now average of c1 and c2 is (50+75)/2 = 62.50% .  
  
* During fifth iteration a=1 and b=1 ;  'a' has covered 2 values and 'b' has covered 3 values out of 4. Hence, coverage for c1 = 50% and c2 = 75%. Now average of c1 and c2 is (50+75)/2 = 62.50% .    
  
![cvgrgp1](https://user-images.githubusercontent.com/113417083/194684320-ece37a14-9f1e-4c6a-9467-16939dca6c23.png)  


**NOTE:** To have higher coverage percentage, increase number of iterations, so the probability of covering all the functions are more.     

  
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


**Example :**   
    
                           module cvgrp_inside_mod;
                               covergroup cvgrp ;
                                     c1: coverpoint p.a;
                                     c2: coverpoint p.b ;
                                endgroup
                                 cvgrp cg;
                           initial begin
                              cg=new;
                           repeat (5) begin
                             void'(p.randomize);
                             cg.sample();
                             $display ("a=%d ; b=%d ; coverage =%.2f",p.a,p.b,cg.get_inst_coverage());     

Here a cover group is defined inside the module whereas the variable are declared inside the class. c1 and c2 are the labels given to the cover points, p.a and p.b are the variables declared in class. A handle is created for covergroup with a user-defined name 'cg'. Using handle name an object is created using the `new` function. 'a' and 'b' variables are randomized using `class_handle.randomize` function during this randomization, the cover group is triggered using the `sample` function, and functional coverage is displayed using the `group_handle.get_inst_coverage()` function.    






![in_mod](https://user-images.githubusercontent.com/113417083/194684338-2041eb18-f7dc-4af7-bbf7-2d0c237c7902.png)





Here variable a can have 4 values that is [0-3] and variable 'b' can have 8 values that is [0-7]. 
* During 1st iteration a=0 and b=0; coverage of c1 is (1/4)*100 = 25% and coverage of c2 is (1/8)*100 = 12.5% ; therefore average of c1 and c2 is (25+
12.5)/2 = 18.75%.   
* During 2nd iteration a=0 and b=2; coverage of c1 is (1/4)*100 = 25% and coverage of c2 is (2/8)*100 = 25% ; therefore average of c1 and c2 is (25+
25)/2 = 25%.    
* During 3rd iteration a=1 and b=1; coverage of c1 is (2/4)*100 = 50% and coverage of c2 is (3/8)*100 = 37.5% ; therefore average of c1 and c2 is (50+
37.5)/2 = 43.75%.   
* During 4th iteration a=0 and b=2; coverage of c1 is (2/4)*100 = 50% and coverage of c2 is (3/8)*100 = 37.5% ; therefore average of c1 and c2 is (50+
37.5)/2 = 43.75%.   
* During 5th iteration a=2 and b=7; coverage of c1 is (3/4)*100 = 75% and coverage of c2 is (4/8)*100 = 50% ; therefore average of c1 and c2 is (75+
50)/2 = 62.50%.   





     
![in_mod1](https://user-images.githubusercontent.com/113417083/194684343-33dec7c3-3129-4e54-85e5-e16806f9022e.png)

  



---------------------------------------------------------------------------------------------------------------------------------------------------------
### 2. Covergroup defined inside a class   

A cover group inside a class can sample variables in that class as well as data values from embedded objects. If the covergroup is defined in a class, it is known as the embedded cover group. Embedded covergroup can be called outside the class with class_handle.covergroup_name .
  
* **Syntax:**  

          class class_name;  
               data_type var;  
   
               covergroup covergroup_instantiate;   
                    label: coverpoint var; 
               endgroup   
 
           endclass   
 

**Example:**  
  
                              class pack;
                                rand  bit [1:0] a;
                                rand  bit [1:0] b;

                                 covergroup cg;
                                    c1: coverpoint a;
                                    c2: coverpoint b;
                                  endgroup
                                  cg =new();
                                 endclass

                             pack p = new();   
 Here cover group is define inside class. . A handle is created for covergroup with a user-defined name 'cg'. Instancing covergroup with handle name is not required inside class and module, instead you can directly use the cover group name. An object is created using the `new` function. During randomization, 'a' and 'b' variables are randomized using `class_handle.randomize` function and the cover group is triggered using the `sample` function.  





![in_class](https://user-images.githubusercontent.com/113417083/194684349-7f5915ad-adb5-4e39-ba66-fc9a541d5c35.png)






Here variables a and b can have 4 values that is [0-3]. 
* During 1st iteration a=0 and b=2; coverage of c1 is (1/4)*100 = 25% and coverage of c2 is (1/4)*100 = 25% ; therefore average of c1 and c2 is (25+
25)/2 = 25%.   
* During 2nd iteration a=0 and b=1; coverage of c1 is (1/4)*100 = 25% and coverage of c2 is (2/4)*100 = 50% ; therefore average of c1 and c2 is (25+
50)/2 = 37.50%.    
* During 3rd iteration a=1 and b=0; coverage of c1 is (2/4)*100 = 50% and coverage of c2 is (3/4)*100 = 75% ; therefore average of c1 and c2 is (50+
75)/2 = 62.50%.   
* During 4th iteration a=0 and b=2; coverage of c1 is (2/4)*100 = 50% and coverage of c2 is (3/4)*100 = 75% ; therefore average of c1 and c2 is (50+
75)/2 = 62.50%.   
* During 5th iteration a=2 and b=0; coverage of c1 is (3/4)*100 = 75% and coverage of c2 is (3/4)*100 = 75% ; therefore average of c1 and c2 is (75+
75)/2 = 75%.     





![in_class1](https://user-images.githubusercontent.com/113417083/194684361-e5f96a94-2cca-49b3-a0af-d08823162d85.png)



---------------------------------------------------------------------------------------------------------------------------------------------------------
### 3. Covergroup defined outside class and module      

Cover group can be defined anywhere within the program, if we are defining covergroup outside module or class we need to instantiate it with a handle name and can be used anywhere inside program by creating an object to the handle using `new `function.  
 
In general,     

                     covergroup covergroup_name;  
                        label l: coverpoint var 1;    
                          ...      
                        label N: coverpoint var N;     
                        endgroup        
                      covergroup_name cg_inst = new();      

**Example:**    
  
                    class cover_group;
                         rand bit [2:0]a;
                         rand bit [1:0]b;
                       endclass
                      cover_group c=new();
                   
                       covergroup cgrp;
                           c1: coverpoint c.a;
                           c2: coverpoint c.b;
                        endgroup 
 
                       module outside;
                         cgrp cg=new();
                         initial begin
                              repeat (5)begin
                              void'(c.randomize());
                               cg.sample();
                              $display("a =%d b=%d; coverage %%= %0.2f",c.a,c.b,cg.get_inst_coverage());
                          end    
Here cover group is defined outside class and module where as the variable are declared inside class. A handle is created for class with a user-defined name 'c', Using this handle name('c') an object is created using the `new` function. Similarly a handle is created for covergroup with a user-defined name 'cg'. Using this handle name an object is created using the `new` function. Cover group is then triggered using `sample` function and the variable a and b are randomized using `randomize `function.   

![out](https://user-images.githubusercontent.com/113417083/194684371-b375489a-6ac2-474a-a71d-dd6bf9e99549.png)


 Here variable a can have 8 values that is [0-7] and variable 'b' can have 4 values that is [0-3]. 
* During 1st iteration a=0 and b=2; coverage of c1 is (1/8)*100 = 12.5% and coverage of c2 is (1/4)*100 = 25% ; therefore average of c1 and c2 is (12.5+
25)/2 = 18.75%.   
* During 2nd iteration a=3 and b=1; coverage of c1 is (2/8)*100 = 25% and coverage of c2 is (2/4)*100 = 50% ; therefore average of c1 and c2 is (25+
50)/2 = 37.5%.    
* During 3rd iteration a=0 and b=0; coverage of c1 is (2/8)*100 = 25% and coverage of c2 is (3/4)*100 = 75% ; therefore average of c1 and c2 is (25+
75)/2 = 50%.   
* During 4th iteration a=6 and b=2; coverage of c1 is (3/8)*100 = 37.5% and coverage of c2 is (3/4)*100 = 75% ; therefore average of c1 and c2 is (37.5+
75)/2 = 56.25%.   
* During 5th iteration a=3 and b=0; coverage of c1 is (3/8)*100 = 37.5%  and coverage of c2 is (3/4)*100 = 75% ; therefore average of c1 and c2 is (37.5+
75)/2 = 56.25%.    

 
![out1](https://user-images.githubusercontent.com/113417083/194684375-ef7a95f1-bac8-40cc-a083-0fac23a3d700.png)  



-------------------------------------------------------------------------------------------------------------------------------------------------------- 
### Triggering a cover group     

Cover groups are generally triggered by the test bench. It is mandatory to trigger cover group for calculating the percentage of the functions covered. Incase if we don't trigger the cover group the measure of functionality covered will be not calculated and hence by default it will display as (0.00%) zero percent covered.     
General way to trigger the cover group explicitly inside the procedural code is by using `sample` function.  
      
There are two different methods to trigger coverage collection in a cover group:       

**1.**  Triggering cover group at respective clock edge.  
* **Syntax :**
 
                    covergroup covergroup_name @(clkedge clk) ; // samples coverpoint at respective clk edge      
                          coverpoint var;  
                    endgroup    

Cover group is triggered during respective edge of clock and the cover points are taken into consideration.    
**Example:**   

                     bit clk;
                    always #5 clk=~clk;
                    covergroup cvgp @ (posedge clk);
                         c1: coverpoint a;
                         c2: coverpoint b;
                       endgroup   
To trigger the cover group we are using clock edges. In this example at every 5ns clock edge varies and during the positive edge of clock the cover group gets triggered and the values of cover points are sampled and randomized.  


![clkk](https://user-images.githubusercontent.com/113417083/194684392-dfa969c9-7598-4cfa-a133-fa03f9dddb82.png)


 Here variable a can have 8 values that is [0-7] and variable 'b' can have 2 values that is 0 and 1. 
* During 1st iteration a=4 and b=1; coverage of c1 is (1/8)*100 = 12.5% and coverage of c2 is (1/2)*100 = 50% ; therefore average of c1 and c2 is (12.5+
50)/2 = 31.25%.   
* During 2nd iteration a=1 and b=0; coverage of c1 is (2/8)*100 = 25% and coverage of c2 is (2/2)*100 = 100% ; therefore average of c1 and c2 is (25+
100)/2 = 62.50%.    
* During 3rd iteration a=1 and b=0; coverage of c1 is (2/8)*100 = 25% and coverage of c2 is (2/2)*100 = 100% ; therefore average of c1 and c2 is (25+
100)/2 = 68.75%.   
* During 4th iteration a=3 and b=0; coverage of c1 is (3/8)*100 = 37.5% and coverage of c2 is (2/2)*100 = 100% ; therefore average of c1 and c2 is (37.5+100)/2 = 68.75%.   
* During 5th iteration a=5 and b=0; coverage of c1 is (4/8)*100 = 50%  and coverage of c2 is (2/2)*100 = 100% ; therefore average of c1 and c2 is (50+
100)/2 = 75%.  



![clk1](https://user-images.githubusercontent.com/113417083/194684395-a4613850-2ec9-4c58-8083-4635a7dd7850.png)







**2.**  Mention the `event `at which the covergroup should be sampled.       

 The coverage event can use a @ to block on signals or events. coverage group can be triggered using "-> event_name" in the procedural code.    
  
* **Syntax :**   

                covergroup covergroup_name @ e; // e is an event name and can be triggered using ->e
                      label: coverpoint var;
                endgroup     
  
**Example:  **
               
                   event e;
                     covergroup cgrp @ e;
                       c1 : coverpoint a;
                       endgroup
                      cgrp cg;
                   initial begin
                      cg = new();
                  repeat (5)begin
                      -> e;
                      a=$random;
                      $display("a = %0d ; coverage = %0.2f",a,cg.get_inst_coverage());
                   end     

Another method used to trigger the cover group is by using events. In this example an event 'e' is defined and triggered using ->e(event_name) this in turn triggers the covergroup and samples the values of every cover points. The advantage of using an event over calling the sample method directly is that you may be able to use an existing event.
 

![event](https://user-images.githubusercontent.com/113417083/194684399-e40bd952-6233-4ad4-bb0f-12440d079953.png)

      
Here variable a can have 4 values that is [0-3]. 
* During 1st iteration a=0 ; coverage of c1 is (1/4)*100 = 25% . 
* During 2nd iteration a=1 ; coverage of c1 is (2/4)*100 = 50% .
* During 3rd iteration a=1 ; coverage of c1 is (2/4)*100 = 50% .
* During 4th iteration a=3 ; coverage of c1 is (3/4)*100 = 75% .
* During 5th iteration a=1 ; coverage of c1 is (3/4)*100 = 75% .
 


![event report](https://user-images.githubusercontent.com/113417083/194684402-55400c5a-ea01-4cb1-9132-2823260a585e.png)


--------------------------------------------------------------------------------------------------------------------------------------------------------

### Conditional Coverage      
 
**1.** Use `iff` keyword to add condition to the coverpoint.   

The most common reason for doing so is to turn off coverage till the specified condition is satisfied so that stray triggers are ignored.     
 Example:    
      
                covergroup covergroup_name;  
                       coverpoint var iff (conditon) { //bins for var}  
                 endgroup      

`iff` is similar to if condition. Whenever the condition inside `iff` is true then only it enters into the bins and checks for the coverage. If the condition is not satisfied or false the bins are ignored and the entire cover point will have (0.00%)zero coverage.  
  
**Example:**
   
                covergroup cvgrp @ (posedge clk);  
                           c1: coverpoint a iff(b==2) {bins b1 = {4};  
                                                       bins b2 = {5};}  
                         endgroup   
  
In this example the coverpoint is defined for variable 'a' and only if the condition (b==2) is satisfied the coverpoint bins are executed. Here If b value is 2 then cover point bins are checked for their condition b1 and b2. Bin b1 is said to be hit/covered only if the variable 'a' is assigned with 4 and similarly bin b2 is said to be hit/covered only if the variable 'a' is assigned with 5. Finally it averages the coverage percentage of the bins and that is termed as overall coverage of that particular coverpoint.   


![iff](https://user-images.githubusercontent.com/113417083/194684405-17ce5488-3892-467d-a417-321d77bdf479.png)


 Here variable a can have 8 values that is [0-7] and variable 'b' can have 4 values that is [0-3].Coverage depends on explicitly defined bins. bins b1
* During 1st iteration a=4 and b=1; checks for 'b' value; iff condition (b==2) is **False**, hence coverage of b1=0% and coverage of bin b2 =0% ; Average coverage of coverpoint is (0+0)/2 = 0.00%.   
* During 2nd iteration a=1 and b=3; checks for 'b' value; iff condition (b==2) is **False**, hence coverage of b1=0% and coverage of bin b2 =0% ; Average coverage of coverpoint is (0+0)/2 = 0.00%.     
* During 3rd iteration a=5 and b=1; checks for 'b' value; iff condition (b==2) is **False**, hence coverage of b1=0% and coverage of bin b2 =0% ; Average coverage of coverpoint is (0+0)/2 = 0.00%.     
* During 4th iteration a=5 and b=2; checks for 'b' value; iff condition (b==2) is **True**, hence coverage of b1=0% and coverage of bin b2 =100% ; Average coverage of coverpoint is (0+100)/2 = 50%.  
* During 5th iteration a=1 and b=1; checks for 'b' value; iff condition (b==2) is **False**, hence coverage of b1=0% and coverage of bin b2 =100% ; Average coverage of coverpoint is (0+100)/2 = 50%.  
* During 6th iteration a=6 and b=1; checks for 'b' value; iff condition (b==2) is **False**, hence coverage of b1=0% and coverage of bin b2 =100% ; Average coverage of coverpoint is (0+100)/2 = 50%.  
* During 7th iteration a=5 and b=0; checks for 'b' value; iff condition (b==2) is **False**, hence coverage of b1=0% and coverage of bin b2 =100% ; Average coverage of coverpoint is (0+100)/2 = 50%.  
* During 8th iteration a=1 and b=2; checks for 'b' value; iff condition (b==2) is **True**, hence coverage of b1=0% and coverage of bin b2 =100% ; Average coverage of coverpoint is (0+100)/2 = 50%.  

![iff1](https://user-images.githubusercontent.com/113417083/194684406-d8742769-61e0-44d4-ad0a-98aa2580ec43.png)

   

**2.** Use the `start `and `stop `functions to control individual instances of cover groups.  

                Covergroup_name cg_inst = new;   
                initial begin     
                     if(condtion)    
                        cg_inst.stop();     
                      else   
                        cg_inst.start();   
                 end   
In the above example if and else statements are used to explain `start` and `stop` functions. This functions can be called anywhere within the procedural code. In general stop and start functions are defined in handle.start() or handle.stop() manner. 

**Example:**  

                     covergroup cgrp;
                        c1: coverpoint s.a;
                        c2: coverpoint s.b;
                        endgroup
                  module cvgrp_start_stop;
                             cgrp cg;
                      initial begin
                          c = new();
                          for(int i=0;i<6;i++) begin
                               void'(s.randomize());
                               cg.sample();
                                $display("a=%d ; b=%d ; coverage = %0.2f",s.a,s.b,cg.get_inst_coverage());
                                if (c.get_inst_coverage()>65)begin
                                c.stop;
                                 $display("if coverage%% is greater than 65%%,stop executing covergroup");
                               end
                            end
In this example the variables a and b are declared inside class. To access those variables from class we created an object with the handle (here handle for class is 's'). After triggering the covergroup the coverage percentage is getting displayed. If the coverage is beyond 65% the execution of coverage crop is stopped using `cg.stop` (group_handle_name.stop) function. Hence the coverage percentage will remain constant, even if new values are assigned to variables the coverpoint ignores those values and shows the previous percentage. Execution can be triggered and continued by using `cg.start` (group_handle.start) function.


![image](https://user-images.githubusercontent.com/113417083/194685030-b8ec4a03-fd76-4e5e-9c42-ac5709e8f1ee.png)



Here variable a can have 8 values that is [0-7] and variable 'b' can have 2 values that is 0 and 1. 
* During 1st iteration a=0 and b=0; coverage of c1 is (1/8)*100 = 12.5% and coverage of c2 is (1/2)*100 = 50% ; therefore average of c1 and c2 is (12.5+
50)/2 = 31.25%.   
* During 2nd iteration a=1 and b=1; coverage of c1 is (2/8)*100 = 25% and coverage of c2 is (2/2)*100 = 100% ; therefore average of c1 and c2 is (25+
100)/2 = 62.50%.    
* During 3rd iteration a=6 and b=0; coverage of c1 is (3/8)*100 = 37.5% and coverage of c2 is (2/2)*100 = 100% ; therefore average of c1 and c2 is (25+
100)/2 = 68.75%.   
* Execution of coverpoints are stopped and hence the coverage percentage remains unchanged. Even though new values of a and b are assigned they are ignored and coverage will not be calculated. 


![start_stop](https://user-images.githubusercontent.com/113417083/194685170-1ce209ce-4a9e-4a58-b4d8-65d768928146.png)



--

-------------------------------------------------------------------------------------------------------------------------------------------------------
### Cross Coverage :  

Cross Coverage is specified between the cover points or variables. Cross coverage is specified using the cross construct.    
Expressions cannot be used directly in a cross. cross coverage can be measured for two or more cover points at the same time. if we are measuring cross coverage of a variable with N values, and of another with M values, internally there will be N * M  bins to store all the combinations of 'NM'.

**Syntax:**   

                     covergroup covergroup_name;
                             label1: coverpoint var1;
                             label2: coverpoint var2;
                             label3:cross label1,label2;
                       endgroup
**Example:**  
    
                        covergroup cg;
                            c1: coverpoint a;
                            c2: coverpoint b;
                            c3: cross c1,c2;
                         endgroup
                          cg = new();  

In this example the cross coverage is carried out between coverpoint c1 and c2. variable a and b are of single bit and hence it can have values either 0 or 1. After execution of c1 and c2, cross of those cover points are calculated by creating a*b implicit bins. Since a and b each have 2 values the cross of this variables will have (2*2) 4 bins.

When we are performing cross operation on cover points it considers individual cover point's coverage percentage and the coverage percentage of N*M bins. Here coverpoint c1 and c2 percentages are calculated and then it calculates coverage for crossed 4 bins. The final coverage will be the average of all the 3 coverpoints.




![cross1](https://user-images.githubusercontent.com/113417083/194684436-46f6cbce-a567-4c8b-bd52-47c31535206d.png)


     
 Here variable a and b can have 2 values that is either 0 or 1 and the cross values are the combination of two coverpoint values, they are {0,0}, {0,1}, 
{1,0} and {1,1}.    
* During 1st iteration a=1 and b=0; coverage of c1 is (1/2)*100 = 50% ; coverage of c2 is (1/2)*100 = 50% ; coverage of c3 is (1/4)*100 = 25% ;  therefore average of c1, c2 and cross c3 is (50+50+25)/3 = 41.67%.   
 
* During 2nd iteration a=1 and b=0; coverage of c1 is (1/2)*100 = 50% ; coverage of c2 is (1/2)*100 = 50% ; coverage of c3 is (1/4)*100 = 25% ;  therefore average of c1, c2 and cross c3 is (50+50+25)/3 = 41.67%.   
   
* During 3rd iteration a=0 and b=1; coverage of c1 is (2/2)*100 = 100% ; coverage of c2 is (2/2)*100 = 100% ; coverage of c3 is (2/4)*100 = 50% ; 
therefore average of c1, c2 and cross c3 is (100+100+50)/3 = 83.33%.   
   
* During 4th iteration a=1 and b=0; coverage of c1 is (2/2)*100 = 100% ; coverage of c2 is (2/2)*100 = 100% ; coverage of c3 is (2/4)*100 = 50% ; therefore average of c1, c2 and cross c3 is (100+100+50)/3 = 83.33%.   
   
* During 5th iteration a=1 and b=1; coverage of c1 is (2/2)*100 = 100%  ; coverage of c2 is (2/2)*100 = 100% ; coverage of c3 is (3/4)*100 = 75% ; therefore average of c1, c2 and cross c3 is (100+100+75)/3 = 91.67%.    
  

**NOTE :** Instead of using cover point's label in cross coverage, we can directly use cross function with the variables name. i,e instead of using "cross c1,c2" we can directly use "cross a, b", this variables implicitly creates two separate cover points for each a and b (similar to coverpoint c1 and c2). Then it creates another coverpoint with the combination of both a, b variables (similar to "cross c1,c2"). Finally coverage percentage is measured using the average of 2 implicitly created cover points and the cross coverpoint.          

-------------------------------------------------------------------------------------------------------------------------------------------------------
**Cross Coverage using both varibale and coverpoints:**    
   
**Example:**   
                       covergroup cvgrp;
                          c1: coverpoint a;
                          c2: coverpoint b;
                          c3: cross a,b;
                        endgroup
  In this example both coverpoint and cross are carried out on variables. Earlier we have seen cross between cover points and cross between the  variables but here we are performing cross between the variables as well as coverpoints for same variables.



![edit](https://user-images.githubusercontent.com/113417083/194684714-0f36180d-3173-49a6-905d-00b06d8879e4.png)



Here variable a and b can have 2 values that is either 0 or 1. Inside covergroup c1,c2 and c3 are cover points,c1 is coverpoint on variable 'a',c2 is coverpoint on variable 'b' and c3 is cross of a and b. Now there arises a conflict in the simulator. The conflict is variable 'a' and 'b' are already defined in cover points, hence we can directly write cross on those cover points c1 and c2. Other wise if we do not use the c1 and c2 then, the simulator will implicitly create another cover points on a and b along with cross of those variables. Therefore in total we will have 5 coverpoints.


* During 1st iteration a=0 and b=1; coverage of c1 is (1/2)*100 = 50% ; coverage of c2 is (1/2)*100 = 50% ;In coverage of c3 implicitly coverpoints for a and b are generated. Hence, cover point c3 will split into 3 seperate parts, c3[0] is for a variable 'a' , c3[1] is for a variable 'b' and c3[2] is for cross of a and b.  
>  coverage of c3: c3[0] is (1/2)*100 = 50% ; c3[1] is (1/2)*100 = 50% ; c3[2] is (1/4)*100 = 25% ;    
The overall average for first iteration is (c1+c2+c3[0]+c3[1]+c3[2])/5;       that is **(50+50+50+50+25)/5 = 45%.**     
* During 2nd iteration a=1 and b=1; coverage of c1 is (2/2)*100 = 100% ; coverage of c2 is (1/2)*100 = 50% ;   
>  coverage of c3: c3[0] is (2/2)*100 = 100% ; c3[1] is (1/2)*100 = 50% ; c3[2] is (2/4)*100 = 50% ;   
 The overall average for first iteration is (c1+c2+c3[0]+c3[1]+c3[2])/5;      that is **(100+50+100+50+50)/5 = 75%.**
* During 3rd iteration a=1 and b=1; coverage of c1 is (2/2)*100 = 100% ; coverage of c2 is (1/2)*100 = 50% ;   
>  coverage of c3: c3[0] is (2/2)*100 = 100% ; c3[1] is (1/2)*100 = 50% ; c3[2] is (2/4)*100 = 50% ;   
 The overall average for first iteration is (c1+c2+c3[0]+c3[1]+c3[2])/5;    that is **(100+50+100+50+50)/5 = 75%.**    
* During 4th iteration a=1 and b=0; coverage of c1 is (2/2)*100 = 100% ; coverage of c2 is (2/2)*100 = 100% ;   
> * coverage of c3: c3[0] is (2/2)*100 = 100% ; c3[1] is (2/2)*100 = 100% ; c3[2] is (3/4)*100 = 75% ;   
 The overall average for first iteration is (c1+c2+c3[0]+c3[1]+c3[2])/5;      that is **(100+100+100+100+75)/5 = 95%.**    
* During 5th iteration a=1 and b=0; coverage of c1 is (2/2)*100 = 100% ; coverage of c2 is (2/2)*100 = 100% ;   
>  coverage of c3: c3[0] is (2/2)*100 = 100% ;  c3[1] is (2/2)*100 = 100% ; c3[2] is (3/4)*100 = 75% ;    
The overall average for first iteration is (c1+c2+c3[0]+c3[1]+c3[2])/5;    that is **(100+100+100+100+75)/5 = 95%.**    


--------------------------------------------------------------------------------------------------------------------------------------------------------

## Coverage Options:

Coverage options control the behavior of the covergroup, coverpoint, and cross. You can specify additional information in the cover group using options. Option method can be specified either for a particular instance or for the entire instances of the program.   

**1. at_least :** 
This is one of the important option that can be defined inside a coverpoint. By using option.at_least we can identify the features which have coveraed for particular number of cycles. Default value of at_least is '1'.         

For example, if there is a variable whose values ranges from 0-7(3-bit), during cover group execution if a particular value is assigned for 2 cycles and rest all are assigned only once. Then use `option.at_least`=2, which covers the values which have assigned atleast for 2 cycles.
  
**2. auto_bin_max**
This option specifies the number of bins that should be created by coverpoint, only when the bins are not defined explicitly.     
  
For example, if there is a variable whose values ranges from 0-7(3-bit), during cover group execution there will be 8 bins generated implicitly. But that  can be altered and user can set the number the of bins by using `option.auto_bin_max`. If option.auto_bin_max=2, only 2 bins are created implicitly instead of 8 bins and whose range are [0:3] for auto[0] and [4:7] for auto[1].   

**3. weight :**    
This options specifies the weightage of a particular coverpoint by multiplying the weight value with the cover point percantage. Using this option accounts for overall coverage percentage but not for coverpoint percentage. If we specify option.weight=0 , we are making that cover point percentage to be multiplied with 0, then that coverpoint percentage will be zero. 
By default the weight of cover point is 1.
* overall percentage is given by formula = sum of all cover point/sum of all weights.
Where, sum of all cover point refers to addition of all cover points multiplied with its weight.
.       sum  of all weights refer to the addition of weights of all cover points.

**Example:**  

                       covergroup cgrp;
                          c1: coverpoint s.a {bins b1 = {1};
                                         bins b2 ={3};
                                         option.at_least=2;}
                          c2: coverpoint s.a {option.weight=2;}
                          c3: coverpoint s.b{option.auto_bin_max=2;}
                        endgroup   

Here in this snippet the cover group options are defined for some particular cover points. `option.at_least `considers only that values which have covered atleast for 2 cycles , `option.weight` is defined for cover point c2 which alters the overall coverage by multiplying the coverpoint percent with 2 and `option.auto_bin_max` is used to generate only 2 bins for the coverpoint c3. The range of first bin is from [0:7] and second bin is [8:15]. 
In this example, weight of c1 is 1(default_value) , weight of c2 is 2(specified using option) and the weight of c3 is 1(default_value).  

**output:**   

![option](https://user-images.githubusercontent.com/113417083/194764363-9f880683-cc79-4f2f-b3f9-754ee6e402cf.png)

 Here variable a can have 8 values that is [0-7] and variable 'b' can have 16 values that is [0-15].Coverage depends on the options used in different coverpoints.
* During 1st iteration a=0 and b=8; For cover point c1, values inside bins must be iterated for atleast 2 cycles till now no bin is covered. Hence coverage of c1 is (0/2)*100 = 0% ; coverage of c2 is (1/8) = 12.5%  {for over all percentage (12.5*2) i,e 25%}; coverage of c3 is (auto[0]+auto[1])/2 ,therefore {1/2}*100 = 50% ; overall percentage is sum of coverpoints/sum of weigth ,(0+25+50)/4 = 18.75%

 * During 2nd iteration a=1 and b=6; coverage of c1 is (0/2) = 0% ; coverage of c2 is (2/8) = 25% {for over all percentage (25*2) i,e 50% }; coverage of c3 is (2/2)*100 = 100 % ; overall percentage is (0+50+100)/4= 37.50% . 
 
 * During 3rd iteration a=1 and b=8; coverage of c1 is (1/2) = 50% ; coverage of c2 is (2/8) = 25% {for over all percentage (25*2) i,e 50% }; coverage of c3 is (2/2)*100 = 100 % ; overall percentage is (50+50+100)/4= 50% .    
 
* During 4th iteration a=3 and b=4; coverage of c1 is (1/2) = 50% ; coverage of c2 is (3/8) = 37.5% {for over all percentage (37.5*2) i,e 75% }; coverage of c3 is (2/2)*100 = 100 % ; overall percentage is (50+75+100)/4 = 56.25% 
 
* During 5th iteration a=4 and b=4; coverage of c1 is (1/2) = 50% ; coverage of c2 is (4/8) = 50% {for over all percentage (50*2) i,e 100% }; coverage of c3 is (2/2)*100 = 100 % ; overall percentage is (50+100+100)/4 = 62.50% 


![option1](https://user-images.githubusercontent.com/113417083/194764263-074b7776-5bab-48f0-a4fe-09e671cc81ab.png)


   

  









   






 


       
    

