#OOP Stack assignment

## M.ASIF
##Roll no.12

package stack;

public class Stack {
 
    public int[] stk=new int[5]; 
    public int top;

public Stack(){

    this.top=-1;
}

public boolean isFull(){

    if(this.top==5-1) {
        return true;
    }
    else {

        return false;
    }
}

public boolean isEmpty(){

    if(this.top==-1) 
    {
        return true;
    }
    else 
    {

        return false;
    }
}

public void push(int num)
{

    if(isFull()==true) 
    {

        System.out.println("Stack Full");
    }
    else
    {

        this.top=this.top+1;
        stk[this.top]=num;
    }
}

public void display(){

    if(isEmpty()==true)
    {

        System.out.println("Stack Empty");
    }
    else
    {

        System.out.println("\nStack Elements");
        for(int a=this.top;a>=0;a--) {
            System.out.print(stk[a]+"\n ");

        }
        System.out.println();
    }
}

public int pop(){

    int num = 0;
    if(isEmpty()==true)
    {
        System.out.print("Stack Empty");
    }
    else
    {

        System.out.print("pop element=");
        num=this.stk[this.top];
        this.top=this.top-1;
        System.out.print(num + "\n");

    }
    return num;
}

public static void main(String[] args)
{

    Stack stkObj=new Stack();
    stkObj.push(1);
    stkObj.push(2);
    stkObj.push(3);
    stkObj.push(4);
    stkObj.display();
    stkObj.pop();
    stkObj.pop();
    stkObj.display();
}

}