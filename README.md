//Demo task

integer x;
x=10;
system.debug ('Varaible,,,' +x);

// demo task1

integer acModel;
string acType;
decimal capacity;
boolean availability;

acModel=0001;
acType= 'Split';
capacity=1.5;
availability=true;
system.debug('In our shop only this AC is availble with model..'+acModel+'with type,,'+acType+'capacity'+capacity);

// Task 1

Integer a = 10;
Integer b = 5;
System.debug('Addition: ' + (a + b));
System.debug('Subtraction: ' + (a - b));
System.debug('Multiplication: ' + (a * b));
System.debug('Division: ' + (a / b));

//Task 2

Decimal principal = 10000;
Decimal rate = 5;
Integer Value = 2;
Decimal simpleInterest = (principal * rate * Value) / 100;
System.debug('Simple Interest: ' + simpleInterest);

//task3

String firstName = 'John';
String lastName = 'Doe';
String fullName = firstName + ' ' + lastName;
System.debug('Full Name: ' + fullName);

//Task 4
integer quantity =100;
integer unitprice = 29;
integer totalPrice = (quantity* unitprice);
System.debug('TotalPrice'+totalPrice);

//task 5
integer lenght =29;
integer breadth=80;
integer area= (lenght*breadth);
system.debug ('Area'+area);

//task6

integer side =90;
integer area1 =(side*side);
system.debug('Area'+area1);

//task7

String name ='Rajkumar';
integer maths=90;
integer science=80;
integer tamil=70;
integer totalMarks= (maths+science+tamil);
system.debug ('Student'+' '+name+' '+ 'scorded total'+' '+ totalMarks +' '+ 'marks');

//task 8

String employeename='Uma';
integer basicpay=20000;
integer HRA = 8000;
integer bonus= 700;
integer totalsalary =(basicpay+HRA+bonus);
System.debug ('Employee'+' '+employeename+' '+ 'received Salary of INR'+' '+totalsalary);

//Task9

string firstname1='maha';
string lastname1='lashmi';
string companyname ='AJSD';
string professionalemail = (firstname1+'.'+lastname1+'@'+companyname+'.com');
system.debug ('professionalemail:' +' '+professionalemail);

//Task10

integer productprice=900;
integer discount =50;
integer finalprice =(productprice*discount/1000);
system.debug('Finalprice' +' '+ finalprice);

//Task 11

string doorno='No.9';
string street='Alwarthriunagar';
string city ='Chennai';
String address=(doorno +' '+street+ ' ' + city);
System.debug ('Address'+' '+ address);

//Task 12
String name2 = 'Meena';
string age='13';
string city2 ='Chennai';
System.debug('My name is '+' '+name2+' '+ 'I am'+ ' '+ age +' '+ 'years old, and I live in '+' '+ city2);

//Task 13

integer LoanAmount=1000;
integer interestRate= 5;
integer tenure =5;//total month
integer monthlyEMI= (LoanAmount+interestRate/tenure);
system.debug ('MonthlyEMI'+' '+monthlyEMI);
