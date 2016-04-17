**Name:** Junaid 
***
**Roll No:** 40

***



### QNO1)Stack in Java?


public class Stack{

    

   public int [] array = new int[10];

   public int top;

  

    

public Stack()

{

    this.top= -1;

}

public boolean isEmpty()

{

       

	if(top == -1)

    	    return true; //stack is empty

	else

	    return false; //stack has some element



}



public boolean isFull()

{

	if(top == (array.length - 1))

    	    return true; //stack is full

	else

	    return false; //stack is not full

}



void push(int num)

{

	if(isFull() == true)

        {

            System.out.println("stack is full");

        }

	else

        {

            top = top + 1;

            array[top] = num;

        }

	    

}





int pop()

{

    int num;

	if(isEmpty() == true)

       System.out.println("stack is empty not posssible to pop any  element");

	else

	{

	        num = arr[top];

		top = top - 1;

	}

	return num;    

}

void display()

{
	if(isEmpty() == true)

     System.out.println("stack is empty");

	else

	{

		System.out.println("stack elements:");

		for(int i = top; i >= 0; i--)

		    System.out.print(arr[i] + "  ");	

                System.out.println();

	}

	  

}



    public static void main(String[] args) {

       

        Stack stkObj = new Stack();

       
        

    stkObj.push(10);

    stkObj.push(15);

    stkObj.push(20);

    stkObj.push(25);

    stkObj.push(30);

    stkObj.push(35);

    stkObj.push(40);

    stkObj.display();

    System.out.println();

    sObj.display();

    

}

}




### QNo2)Array in Sorted form?



public class SortArray {
    
public int [] array;

public SortArray (int [] arr)

{

this.array = arr;

}

public void Sort(int [] ar)

{

int temp;

for(int i = 0; i < ar.length; i++)

{ 

    for(int j = i + 1; j < ar.length; j++)

     if( ar[j] < ar[i])

      {

          temp = ar[i];

          ar[i] = ar[j];

          ar[j] = temp;

      }

}

}

public void display()

{ 

for(int i=0; i< array.length; i++) 

    System.out.println(array[i]);

  

}

    public static void main(String[] args) 

    {

        int[] a={52,9,6,48,30}; 


        SortedArray obj= new SortedArray(a);

        System.out.println("array before sorted");

        obj.display();

         obj.Sort(a); 

         System.out.println("array in sorted form");

         obj.display();

    }
    
}
