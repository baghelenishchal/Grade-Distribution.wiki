Welcome to the Grade-Distribution wiki!
Given is the data-set of 1000 students' performance in an exam.

Sample Input:

The data-set contains four features (i.e  gender, physics, chemistry and maths)

   gender  physics  chemistry  maths  
0  female       72         72     74   
1  female       69         90     88  
2  female       90         95     93   

Objective:
Add a new column consisting mean of the three subjects score (i.e (p+c+m)/3 ) store this in column named "Percentage" 
Assign grades to students on the basis of their mean score and store it in a new column named "Grade", the grading rule is given below  

Grading:

`above 80 = A Grade `
`70 to 80 = B Grade `
`60 to 70 = C Grade `
`50 to 60 = D Grade `
`40 to 50 = E Grade `
`below 40 = F Grade ( means Fail ) `
 
Sample Output:

Save the output file in following directory:   "/code/P3_eval.csv"

   gender  physics  chemistry  maths  Percentage Grade
0  female       72         72     74   72.666667     B
1  female       69         90     88   82.333333     A
2  female       90         95     93   92.666667     A