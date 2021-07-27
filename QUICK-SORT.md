`public class Main
{  

    static void swap(int[] arr,int i,int j){
    int t = arr[i];
    arr[i] = arr[j];
    arr[j] = t;
}
    
    static int partition(int[] arr,int low,int high){

        int pivot = arr[high];
        int i = low - 1;
        
        for(int j=low;j<high;j++){
            if(arr[j]<pivot){
                i++;
                swap(arr,i,j);
            }
        }
        swap(arr,i+1,high);
        return (i+1);
    }
    
    static void quick(int[] arr,int low,int high){
        if(low<high){
            int pivot = partition(arr,low,high);
            
            quick(arr,low,pivot-1);
            quick(arr,pivot+1,high);
        }
    }
    
	public static void main(String[] args) {
		System.out.println("Hello quick sort");
		
		int[] arr = {4,78,1,3,45,67,23};
		quick(arr,0,arr.length-1);
		for(int i:arr)
		System.out.print(" " + I);
		
    }
}
`