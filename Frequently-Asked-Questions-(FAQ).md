# Frequently Asked Questions (FAQ)

**__1. What `Killed` Sublert execution?__**

If you did not manually kill Sublert execution, the kernel may have done it especially if you're monitoring a huge number of domains. The kernel would only kill a process under exceptional circumstances such as extreme resource starvation such as memory and swap starvation, you may want to resize your droplet to add more memory and swap.

**__2. How can I `batch import` domains to monitor?__**

Sublert only supports adding domains to monitor separately, one by one, but batch importing of domains is on the roadmap. In the meanwhile, you can edit `domains.txt` file to add your domains but be careful and remove any `empty` `newline` before saving the text file.