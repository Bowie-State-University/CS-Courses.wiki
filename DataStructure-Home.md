**COSC 204 Data Structure & Algorithms**

***
[Course PPTs and Source Code](https://github.com/Bowie-State-University/CS-Courses/tree/master/COSC214_Data_Structure)

***

Project 1:  Big O
* [Install Eclipse c++ on Window](https://www.youtube.com/watch?v=KfKvDIrabUw)
* [Install Eclipse c++ on Mac](http://www.macobserver.com/tmo/article/write_c_c_on_mac_with_eclipse_no_xcode)

* Create a personType object in main. The project source code can be find [here](https://github.com/Bowie-State-University/CS-Courses/tree/master/COSC214_Data_Structure/projects/Ch01_BigO)

* Part 1 Submission
   * Source code
   * test cases with screenshots.
* part 2 submission (optional Word Format)

Project 2: Linked List
* **Implementing a linked list with following functions. See page 278 for an example.**

>
    nodeType* buildListBackward(); //add elements to the end of the a linkedlist
    void print(); //print the linkedList
    bool search(int searchItem) //search an item
    void deleteNode(int deleteItem); //delete an item

Project 3 (Lab): LinkedList with class (see linkedList source code)
>
    class linkedList{
      public:
        nodeType* addNode(int element); //add elements to the end of the a linkedlist
        void print(); //print the linkedList
        bool search(int searchItem) //search an item
        void deleteNode(int deleteItem); //delete an item
    };
 
Project 4 (Homework): Recursive functions

Project 5 (Lab and homework): Implement stack with an array
* myStack.h
* myStack.cpp
* myStackMain.cpp

test case: empty stack, full stack, half-full stack

example: to test the function isFull(). Assume the max size of the stack is 100. Here is the list of the test cases

1. before push(), isFull() =F
1. push (1) isFull() =F
1. push (2) isFull() =F
1. ...
1. ...
1. push (100) isFull() =T
1. push (101) isFull() =T

>
    class myStack{
      public:
      void initializeStack();
      //Function to initialize the stack to an empty state.
      //Postcondition: stackTop = 0;
      //
      bool isEmptyStack();
      //Function to determine whether the stack is empty.
      //Postcondition: Returns true if the stack is empty,
      //    otherwise returns false.
      //   
      bool isFullStack();
      //Function to determine whether the stack is full.
      //Postcondition: Returns true if the stack is full,
      //    otherwise returns false.
      //      
      void push(int);
      //Function to add newItem to the stack.
      //Precondition: The stack exists and is not full.
      //Postcondition: The stack is changed and newItem is
      //    added to the top of the stack.
      //      
      int top() const;
      //Function to return the top element of the stack.
      //Precondition: The stack exists and is not empty.
      //Postcondition: If the stack is empty, the program 
      //    terminates; otherwise, the top element of the stack
      //    is returned.
      //      
      void pop();
      //Function to remove the top element of the stack.
      //Precondition: The stack exists and is not empty.
      //Postcondition: The stack is changed and the top element is
      //    removed from the stack.
      //     
      myStack(int stackSize = 100); 
      //Constructor
      //Create an array of the size stackSize to hold 
      //the stack elements. The default stack size is 100.
      //Postcondition: The variable list contains the base address 
      //   of the array, stackTop = 0, and maxStackSize = stackSize
      //  
      int size();
      // return the number of the elements in the stack
      //
      void reverse(myStack &otherStack);
      // return the number of the elements in the stack
      //
      void print();
      // print each element
      // 
      int search(int element);
      // the 1-based position from the top of the stack where the object is located; 
      // the return value -1 indicates that the object is not on the stack.
      // the topmost item on the stack is considered to be at distance 1.
      ~myStack(); 
      //Destructor
      //Remove all the elements from the stack.
      //Postcondition: The array (list) holding the stack 
      //    elements is deleted.
      //      
      private:
        int maxStackSize; //variable to store the maximum stack size
        int stackTop;     //variable to point to the top of the stack
        int *list; //pointer to the array that holds the stack elements
      };

Project 6 (Lab and homework): Implement stack with linkedList
* myStackLinkedList.h
* myStackLinkedLis.cpp
* myStackMainLinkedLis.cpp

test case: empty stack, full stack, half-full stack

example: to test the function isFull(). Assume the max size of the stack is 100. Here is the list of the test cases

1. before push(), isFull() =F
1. push (1) isFull() =F
1. push (2) isFull() =F
1. ...
1. ...
1. push (100) isFull() =T
1. push (101) isFull() =T

>
    class myStackLinkedLis{
      public:
      void initializeStack();
      //Function to initialize the stack to an empty state.
      //Postcondition: stackTop = 0;
      //
      bool isEmptyStack();
      //Function to determine whether the stack is empty.
      //Postcondition: Returns true if the stack is empty,
      //    otherwise returns false.
      //   
      bool isFullStack();
      //Function to determine whether the stack is full.
      //Postcondition: Returns true if the stack is full,
      //    otherwise returns false.
      //      
      void push(int);
      //Function to add newItem to the stack.
      //Precondition: The stack exists and is not full.
      //Postcondition: The stack is changed and newItem is
      //    added to the top of the stack.
      //      
      int top() const;
      //Function to return the top element of the stack.
      //Precondition: The stack exists and is not empty.
      //Postcondition: If the stack is empty, the program 
      //    terminates; otherwise, the top element of the stack
      //    is returned.
      //      
      void pop();
      //Function to remove the top element of the stack.
      //Precondition: The stack exists and is not empty.
      //Postcondition: The stack is changed and the top element is
      //    removed from the stack.
      //     
      myStackLinkedLis(); 
      //Constructor
      //Create an array of the size stackSize to hold 
      //the stack elements. The default stack size is 100.
      //Postcondition: The variable list contains the base address 
      //   of the array, stackTop = 0, and maxStackSize = stackSize
      //  
      int size();
      // return the number of the elements in the stack
      //
      void reverse();
      // reverse the stack
      //
      void print();
      // print each element
      // 
      int search(int element);
      // the 1-based position from the top of the stack where the object is located; 
      // the return value -1 indicates that the object is not on the stack.
      // the topmost item on the stack is considered to be at distance 1.
      ~myStackLinkedLis(); 
      //Destructor
      //Remove all the elements from the stack.
      //Postcondition: The array (list) holding the stack 
      //    elements is deleted.
      //      
      private:
        nodeType<int> *stackTop;     //variable to point to the top of the stack
      };

Project 7 (Lab and homework): Pick up a file from Github (https://github.com/Bowie-State-University/ReadablilityCaculate/tree/master/inputs).  Create a list of word-abbreviation pair from the file by manually checking the each row using a queue. Count the number of the abbreviations and its occurrence in the file.

https://github.com/Bowie-State-University/CS-Courses/tree/master/COSC214_Data_Structure/Source%20Code/Chapter%208%20Source%20Code/Ch8_QueueAsArray.

Project 8: Hash code
* https://github.com/Bowie-State-University/CS-Courses/tree/master/COSC214_Data_Structure/projects/Ch9_ProgExercise7
* Implement functions in the header file.
* Test it with the main function

Project 9: selectionSortLinked
* [source code] (https://github.com/Bowie-State-University/CS-Courses/tree/master/COSC214_Data_Structure/projects/Ch10_ProgExercise1)
* Implement two functions

>

        template<class elemType>        
        void unorderedLinkedList<elemType>::selectionSortLinked(nodeType<elemType>* &head)
 	{
 	//add your code here
 	//you need to use the method unorderedLinkedList
 	}
 	 
 	template<class elemType>
 	void unorderedLinkedList<elemType>::minLocation
 	(nodeType<elemType>* &trailSmall,
 	nodeType<elemType>* &small)
 	{
 	//add your code here
 	}