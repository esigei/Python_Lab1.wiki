I. Introduction This repository contains assignments for Lab 1 for UMKC CS5590 APS - Python Programming Class for fall 2018. There were 5 parts to the assignment.

II. Objectives

Search in a string and find the first non-repeated characters in that string Input: Deep data structure Output: p

Suppose you have two files. And what is inside the files are as follows: File1:“This time, we are going to learn how to write programs that recognize objects in images using deep learning. In other words, we are going to explain the black magic that allows Google Photos to search your photos based on what is in the picture” File2:“this we to are in the that your on based what is how other”

Program a code such that you remove everything in the File1 which is inside File2. The output of File1 will be: “time, going learn write programs recognize objects images using deep learning. words, going explain black magic allows Google Photos search photos picture”

Consider the following scenario. You have a list of students who are attending class "Python" and another list of students who are attending class "Web Application". Find the list of students who are attending “python” classes but not “Web Application”

Write a python program to create the following management systems. a. Hospital admission System (e.g. classes Patient, Doctor, Medical Admission Clerk Book, Nurse, etc.) Prerequisites: a. Your code should have at least five classes b. Your code should have init constructor in all the classes c. Your code should show inheritance at least once d. Your code should have one super call e. Use of self is required f. Use at least one private data member in your code g. Use multiple Inheritance at least once h. Create instances of all classes and show the relationship between them

program a code which download a webpage contains a table using Request library, then parse the page using Beautifusoup library. You should save all the information of the table in a file. Sample input: https://www.fantasypros.com/nfl/reports/leaders/qb.php?year=2015 Sample output: Save the table in this link into a file

III. Approaches/Methods

Program 1: The purpose of this program was to accept the string “Deep data structure” as input and return the first non-repeating character, ignoring case. The output should return ‘p’ as the first non-repeating character. Using two different approaches we show that this can be accomplished using simple techniques. In the first example, two for loops where utilized. The first loop iterated letter by letter. During the first pass if the letter is not already in the counter a value of 0 is assigned. At the end of the fist pass all letters have non-zero values except for ‘p’ , ‘s’ and ‘c’ since they only occur once, all retain the initial 0 value. On second pass when the for loop gets to ‘p’ the value becomes 1 which results in the second for loop being True which returns the letter ‘p’. For the second approach we used the collections module and the counter function. This approach was much more straightforward than the first approach and also used less lines of code. For this approach we defined a function ‘string_find’ which accepted a string (x). Using .replace and .lower() functions spaces where removed and all letters were made lowercase as was done for the first approach above. The string was then passed to the function Counter() from the collections module. This function is dict subclass for counting hashable objects. This returned the dict ({'e': 3, 't': 3, 'd': 2, 'a': 2, 'r': 2, 'u': 2, 'p': 1, 's': 1, 'c': 1}) which we then iterated over using a single line generator comprehension expression. Finally returning the 0th element which is ‘p’ and represents the first non-repeating character. Should we have returned the 2nd value i.e. c[1] this would have returned ‘s’ which is the second non-repeating value in the input string. The code for the second approach is shown below.

import collections

def string_find(x):

    x2 = x.replace(' ','')
    x2 = x2.lower()
    c = collections.Counter(x2)

    y = [char for char in x2 if c[char] ==1]

    print (x)
    print (y[0])
string_find('Deep data structure')
Program 2:

The second program was designed to evaluate two text files. The first file contained the following entry, “This time, we are going to learn how to write programs that recognize objects in images using deep learning. In other words, we are going to explain the black magic that allows Google Photos to search your photos based on what is in the picture” whereas, File 2 contained the following, “this we to are in the that your on based what is how other. The purpose of the program was to remove all words from file 1 that are present in file 2 and then return as text output. The final output should be ““time, going learn write programs recognize objects images using deep learning. words, going explain black magic allows Google Photos search photos picture”.

This was completed succinctly by utilizing the numpy module and ‘loadtxt’ functions with just 4 lines of code as shown. File 1 and file 2 were loaded into variables f1 and f2 respectively with dtype = U25. Then using a single line list comprehension statement words present in file 2 were removed from file 1. The list was then unpacked using the ‘*’ operator and printed as output.

import numpy as np

f1 = np.loadtxt('file1.txt', dtype='U25')
f2 = np.loadtxt('file2.txt', dtype='U25')

c = [i for i in f1 if not i in np.char.capitalize(f2) and not i in f2]

print (*c)
Program 3:

The 3rd program was simply to take two lists and return the unique entries present in list 1. For a list of students who are attending class "Python" and another list of students who are attending class "Web Application" find the list of students who are attending “python” classes but not “Web Application.”

This was done using a similar list comprehension statement as was used in program 2.

python = ['Alex', 'Ahmed', 'Desai', 'Kumar', 'Vinay','Raju', 'Jeff', 'Harshini' ]
web_app = ['Desai', 'Kumar', 'Tasnin', 'Aihan', 'Trinh', 'Xie', 'Zubair']
# used a similiar list comprehension as used for part2
python_only = [i for i in python if not i in web_app]
print('Python Students:')
print(python,'\n')
print('Web App Students:')
print(web_app,'\n')
print('Python only students:')
print(python_only)
Program 4:

This program focused on object oriented aspects of python of which the purpose was to design a mock hospital management program which contains various classes and objects (e.g. classes Patient, Doctor, Medical Admission Clerk, Book, Nurse, etc.) The code must contain at least five classes which utilizes a init constructor for all the classes. Additionally, the code must show inheritance at least once, have one super call, one private data member and multiple Inheritance. These requirements are commented throughout the program below.

class Hospital:
    # Hospital class constructor to initialize the name,city and state of hospital
    def __init__(self,name, city, state):
        self.name = name
        self.city = city
        self.state = state
    # Method to print the details of Hospital;name, city and State
    def hospDetails(self):
        print(self.name, self.city, self.state)
# Class Doctor gives first and last name of the Doctor
class Doctor:
    # Doctor class constructor to initialize first and last name of doctor.
    def __init__(self, fname, lname):
        self.fname = fname
        self.lname = lname
    # Method to print out first and last name of doctors
    def doctors(self):
        print(self.fname, self.lname)
#Nurse class give the names of Nurses
class Nurse:
    # Nurse class constructor to initialize first and last name of Nurse.
    def __init__(self,fname,lname):
        self.fname = fname
        self.lname = lname
    #  Method to print first and last name of the nurse
    def nurses(self):
        print(self.fname, self.lname)
# Patient class to give names of a Patient and Admission Number.
class Patient:
    # Patient class constructor to initialize first, last name and admission Number of a Patient.
    def __init__(self, fname,lname,adm):
        self.fname = fname
        self.adm = adm
        self.lname= lname
    # Method to print patients names,first and last
    def patients(self):
        print(self.fname,self.lname,self.adm)

    #  Private Patient data member to print patient's last name and Admission number
    def __patidentity(self):
        __privPatient={self.lname:self.adm} # dictinary to hold patient last name and Admission as key,value respectively
        for key,value in __privPatient.items():
            print(key, value)
    # public method to call the private class data member(patidentity)
    def patshortcut(self):
        self.__patidentity()
# Class to give names of the hospital clerk
class AdmissionClerk:
    # AdmissionClerk class contractor;initialize first and last name of the clerk
    def __init__(self,fname,lname):
        self.fname=fname
        self.lname=lname
    # method to print ou names of hospital clerk
    def clerk(self):
        print(self.fname,self.lname)
# Class Book inherits from the parent classes Hospital and Patient; Gives the booking details: Hospital,patient and Date
class Book(Hospital,Patient):
    # Constructor initializing Book class objects
    def __init__(self,hname,hcity,hstate,pfname,plname,padm,date):
        Patient.__init__(self,pfname,plname,padm) # Invokes the parent class Patient objects
        super().__init__(hname,hcity,hstate) # initialization of parent Hospital class objects
        self.date=date
    # Book class method to display the booking details,Hospital,patient name and date
    def bookingdetail(self):
        print("HosName:",self.name,"City:",self.city,"State:",self.state,"PatientNames:",self.fname,self.lname,self.adm,"Date:",self.date)
# Class specialization which is Doctor class' child gives the doctors' area of specialization
class Specialization(Doctor):
    # specialization class constructor
    def __init__(self,fname,lname,speciality):
        super().__init__(fname,lname) # Invokes and initialize the parent class Doctor objects and methods
        self.speciality =speciality
    # Display Doctor's name and area of specialization
    def specialityinfo(self):
        print("FirstName:",self.fname,"LastName",self.lname,"Specialization:",self.speciality)
hospital = Hospital("KUMED",'Overland Park',"Kansas")
doctor=Doctor('Pat', 'Robert')
nurse=Nurse('Ali','Mohammed')
patient=Patient('nick',' Johns','301')
clerk=AdmissionClerk('Johnson','Ellena')
booking=Book(hospital.name,hospital.city,hospital.state,patient.fname,patient.lname,patient.adm,'09/26/2018')
specialdoctor=Specialization(doctor.fname,doctor.lname,"Oncology")
print("Hospital Details:")
hospital.hospDetails()
print("Doctor Details: ")
doctor.doctors()
print("Nurse Details:")
nurse.nurses()
print("Patient Full Details:")
patient.patients()
print("Patient Shortcut:Last Name and Admission Number:")
patient.patshortcut()
print("Hospital Clerk: ")
clerk.clerk()
print("Hospital Booking Details:")
booking.bookingdetail()
print("Doctors Area of Specialization:")
specialdoctor.specialityinfo()
Program 5:

The purpose of this program was to download a webpage containing a table using Request library and then parse the page using the Beautifulsoup library. The information on the table is saved to a file.

Website input: https://www.fantasypros.com/nfl/reports/leaders/qb.php?year=2015 Output: Contents of Table saved to file

Again we did this using two approaches. The first satisfies the requirement to use Beautifulsoup library whereas the second approach is much simpler and requires less coding but uses the pandas library. For the first approach, the two libraries required where urllib.request and bs4. The URL was loaded in the bs4 object called ‘soup’ . The table was found on page using the soup.find(‘table’) expression. Table rows were found using the table.find_all(‘tr’) which identified all the ‘tr’ tags which is used to separate each row in HTML code. The x was then passed the value that represents the total number of rows using the len(table.findAll(‘tr’) expression. Setting an initial counter variable (counter) and using an outside while loop such that count < x an internal loop was ran to iterate over each row and save to a csv file.

link = 'https://www.fantasypros.com/nfl/reports/leaders/qb.php?year=2015'
source = urllib.request.urlopen(link).read()
soup = bs.BeautifulSoup(source, 'lxml')
table = soup.find('table')
table_rows = table.find_all('tr')
x = (len(table.findAll('tr')))
count = 0
with open('fantasypros_parse2015.csv', 'a') as f:
    while count<x:
        for tr in table_rows[1:x]:
            td = tr.find_all('td')
            row = [i.text for i in td]
            print(row)
            count = count + 1
            row = str(row)
            f.write('\n')
            f.write(row)`
A simpler approach involves using the pandas library as shown below. This uses the built function pd.read.html(). Since this returns all table data on a webpage table[0] was used to define the first table.

import pandas as pd
# import lxml
url = 'https://www.fantasypros.com/nfl/reports/leaders/qb.php?year=2015'
table = pd.read_html(url)
table = table[0]
# table[0].to_csv("testParse3.csv")
# f=pd.read_csv('testParse3.csv')
# below code defines the columns
col = ['Rank', 'Player', 'Team', 'Points', 'Games', 'Avg']
file = table[col]
file.to_csv('testParse3.csv', index=False)
