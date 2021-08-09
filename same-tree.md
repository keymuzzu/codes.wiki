``
class Solution {
    boolean status = true;
    void inorder(TreeNode p,TreeNode q){
        
      if(p==null && q==null)
          return;
        if(p==null && q!=null || p!=null && q==null){
            status = false;
            return;
        }
        
        inorder(p.left ,q.left);
        if(p.val!=q.val)
        status = false;
        inorder(p.right,q.right);
        
        
    }
    public boolean isSameTree(TreeNode p, TreeNode q) {
      
        
       inorder(p,q);
        return status;
        
        /*also a good sol
        
        public boolean isSameTree(TreeNode p, TreeNode q) {
        if(p==null && q==null){
            return true;
        }
        else if(p==null || q==null){
            return false;
        }
        else if(p.val!=q.val){
            return false;
        }
        
        return isSameTree(p.left,q.left) && isSameTree(p.right,q.right);
        
    }
        */
        
        
    }
}
``