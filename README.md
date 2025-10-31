# Add-Two-Numbers
class Solution:     def addTwoNumbers(self,l1,l2):         d=c=ListNode(0)         s=0         while l1 or l2 or s:             s,(v)=divmod(s+(l1.val if l1 else 0)+(l2.val if l2 else 0),10)             c.next=ListNode(v)             c=c.next             l1=l1.next if l1 else None             l2=l2.next if l2 else None         return d.next
