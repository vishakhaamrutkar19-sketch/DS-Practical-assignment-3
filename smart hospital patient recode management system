Smart Hospital Patient Record Management System
Name: ALIASGAR Roll No: 12
Division: 4 Batch: 1
Problem Statement
A hospital requires a system to efficiently manage patient records. The system should allow hospital staff to
register new patients, search patients, and display all patient records. Since the number of patients changes
frequently, the records should be maintained using a Linked List to support dynamic insertion and deletion. Each
patient should be assigned a unique Patient ID, enabling quick retrieval of patient information using a Hash
Table. If multiple Patient IDs map to the same hash location, the system should implement a suitable collision
resolution technique such as Chaining or Open Addressing to ensure efficient data retrieval.
This solution uses a singly Linked List for storing all records and a Hash Table (size 10) with Chaining for fast
search by Patient ID.
Source Code
program3.cpp
1 #include <iostream>
2 #include <string>
3 #include <limits>
4 using namespace std;
5 struct Patient
6 {
7 int id;
8 string name;
9 int age;
10 string disease;
11 Patient* next; // Linked List pointer
12 Patient* hashNext; // Hash Table pointer
13 14 15 16 17 };
Patient* head = NULL;
const int SIZE = 10;
Patient* hashTable[SIZE] = {NULL};
int hashFunction(int id)
18 {
19 return id % SIZE;
20 }
21 void registerPatient()
22 {
23 24 25 26 27 28 29 Patient* p = new Patient;
cout << "Enter Patient ID: ";
cin >> p->id;
// Check for duplicate ID
int index = hashFunction(p->id);
Patient* temp = hashTable[index];
while (temp != NULL)
30 {
31 32 {
33 34 35 36 }
37 38 }
39 40 if (temp->id == p->id)
cout << "Patient ID already exists!\n";
delete p;
return;
temp = temp->hashNext;
cin.ignore(numeric_limits<streamsize>::max(),
cout << "Enter Patient Name: ";
'\n');
getline(cin, p->name);
cout << "Enter Age: ";
cin >> p->age;
cin.ignore(numeric_limits<streamsize>::max(),
'\n');
41 42 43 44 45
46 47 48 49 50 51 52 53 cout << "Enter Disease: ";
getline(cin, p->disease);
// Insert into Linked List
p->next = head;
head = p;
// Insert into Hash Table using Chaining
p->hashNext = hashTable[index];
hashTable[index] = p;
54
55 cout << "Patient registered successfully!\n";
56 }
57 void searchPatient()
58 {
59 60 61 62 63 64 int id;
cout << "Enter Patient ID to search: ";
cin >> id;
int index = hashFunction(id);
Patient* temp = hashTable[index];
while (temp != NULL)
65 {
66 if (temp->id == id)
67 {
68 69 70 71 72 73 cout << "\nPatient Found!\n";
cout << "ID: " << temp->id << endl;
cout << "Name: " << temp->name << endl;
cout << "Age: " << temp->age << endl;
cout << "Disease: " << temp->disease << endl;
return;
74 }
75 temp = temp->hashNext;
76 }
77
78 79 }
80 81 {
82 83
84 85 {
86 87 88 }
89 90 91 {
92 93 94 95 96 97 }
98 }
99 int main()
100 {
101 int choice;
102 do
103 {
104 105 cout << "Patient not found!\n";
void displayPatients()
Patient* temp = head;
if (temp == NULL)
cout << "No patient records available.\n";
return;
cout << "\n--- All Patient Records ---\n";
while (temp != NULL)
cout << "\nPatient ID: " << temp->id << endl;
cout << "Name: " << temp->name << endl;
cout << "Age: " << temp->age << endl;
cout << "Disease: " << temp->disease << endl;
temp = temp->next;
cout << "\n--- Hospital Management System ---\n";
cout << "1. Register Patient\n";
106 107 108 109 110 111 113 114 115 116 117 118 119 120 121 122 123 124 125 126 128 129 130 }
112 {
127 }
} while (choice != 4);
return 0;
cout << "2. Search Patient\n";
cout << "3. Display All Patients\n";
cout << "4. Exit\n";
cout << "Enter your choice: ";
cin >> choice;
switch (choice)
case 1:
registerPatient();
break;
case 2:
searchPatient();
break;
case 3:
displayPatients();
break;
case 4:
cout << "Exiting program...\n";
break;
default:
cout << "Invalid choice!\n";
Output (Sample Run)
Test inputs: register 101, 111 and 205; try duplicate ID 101; search 111 (found) and 999 (not found); display all;
exit. IDs 101 and 111 both hash to index 1 (id % 10), which demonstrates a collision.
TERMINAL
PS C:\> g++ program3.cpp -o program3
PS C:\> .\program3.exe
--- Hospital Management System ---
1. Register Patient
2. Search Patient
3. Display All Patients
4. Exit
Enter your choice: 1
Enter Patient ID: 101
Enter Patient Name: Ravi Sharma
Enter Age: 45
Enter Disease: Diabetes
Patient registered successfully!
--- Hospital Management System ---
1. Register Patient
2. Search Patient
3. Display All Patients
4. Exit
Enter your choice: 1
Enter Patient ID: 111
Enter Patient Name: Anita Desai
Enter Age: 32
Enter Disease: Fever
Patient registered successfully!
--- Hospital Management System ---
TERMINAL
1. Register Patient
2. Search Patient
3. Display All Patients
4. Exit
Enter your choice: 1
Enter Patient ID: 205
Enter Patient Name: Rahul Patil
Enter Age: 28
Enter Disease: Asthma
Patient registered successfully!
--- Hospital Management System ---
1. Register Patient
2. Search Patient
3. Display All Patients
4. Exit
Enter your choice: 1
Enter Patient ID: 101
Patient ID already exists!
--- Hospital Management System ---
1. Register Patient
2. Search Patient
3. Display All Patients
4. Exit
Enter your choice: 2
Enter Patient ID to search: 111
Patient Found!
ID: 111
Name: Anita Desai
Age: 32
Disease: Fever
--- Hospital Management System ---
1. Register Patient
2. Search Patient
3. Display All Patients
4. Exit
Enter your choice: 2
Enter Patient ID to search: 999
Patient not found!
--- Hospital Management System ---
1. Register Patient
2. Search Patient
3. Display All Patients
4. Exit
Enter your choice: 3
--- All Patient Records ---
Patient ID: 205
Name: Rahul Patil
TERMINAL
Age: 28
Disease: Asthma
Patient ID: 111
Name: Anita Desai
Age: 32
Disease: Fever
Patient ID: 101
Name: Ravi Sharma
Age: 45
Disease: Diabetes
--- Hospital Management System ---
1. Register Patient
2. Search Patient
3. Display All Patients
4. Exit
Enter your choice: 4
Exiting program...
Data Structure Layout
Hash Table (Chaining)
index 1 : [111 Anita Desai] -> [101 Ravi Sharma] -> NULL index 5 : [205 Rahul Patil] -> NULL
(collision handled by chain)
Linked List (new patient inserted at head)
head -> [205 Rahul Patil] -> [111 Anita Desai] -> [101 Ravi Sharma] -> NULL
Explanation
registerPatient() first checks the hash chain for a duplicate ID, then inserts the new node at the head of the
linked list and at the head of its hash chain.
searchPatient() computes id % 10 and walks only that one chain, so lookup is much faster than scanning the
whole list.
displayPatients() traverses the linked list from head to NULL, so the newest patient is shown first.
