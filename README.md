def generate(int,subsets,ans,nums):
    if(ind==len(nums)):
       ans.append(subset.copy())
       return
    subset.append(nums[int])
    generate(ind+1,subset,ans,num)
    subset.pop()
    generate(ind+1,subset,ans,nums)
def subset(nums):
    ind=0
    ans=[]
    subset=[]
    generates(ind,subset,ans,nums)
    return ans
nums=list(map(int,input().split()))
print(subset(nums))
