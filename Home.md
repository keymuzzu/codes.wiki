Welcome to the codes wiki!

**Merge sort**

`import java.util.*;
class sort{
    
    void mergeSort(int a[],int l,int m,int r){
        int n1 = m -l + 1; //init left temp array size
        int n2 = r-m ;    //init right temp array size

        int l_arr[] = new int[n1];
        int r_arr[] = new int[n2];

        for(int i=0;i<n1;i++)
            l_arr[i] = a[l+i]; //fill elements
        for(int i=0;i<n2;i++)  // in both the array
            r_arr[i] = a[m+i+1];
            
        int i = 0,j = 0,k = l;

        while(i<n1 && j<n2){   // compare left and right array
            if(l_arr[i]<r_arr[j]){
                a[k] = l_arr[i];
                i++;
            }
            else{
                a[k] = r_arr[j];
                j++;
            }
            k++;
        }
        while(i<n1){                 // fill the remaining elements
            a[k++] = l_arr[i++];
        }
        while(j<n2){
            a[k++] = r_arr[j++];
        }
    }
    
    public void split(int a[],int l,int r){
        if(l<r){
            int mid = (l+r)/2;
            split(a,l,mid);
            split(a,mid+1,r);
            mergeSort(a,l,mid,r);
        }
    }
    //end of sort class
}

class Main{
    
    public static void main(String args[]){
    int arr[] = {22,20,18,16,15,17,10};
    for(int i:arr)
    System.out.print(i + " ");
    int l = 0, r = arr.length-1;
    sort s = new sort();
    s.split(arr,l,r);
    System.out.println();
    for(int i:arr)
    System.out.print(i + " ");
    }
}`