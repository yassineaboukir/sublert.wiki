# Frequently Asked Questions (FAQ)

**__1. What `Killed` Sublert execution?__**

If you did not manually kill Sublert execution, the kernel may have done it especially if you're monitoring a huge number of domains. The kernel would only kill a process under exceptional circumstances such as extreme resource starvation such as memory and swap starvation, you may want to resize your droplet to add more memory and swap.