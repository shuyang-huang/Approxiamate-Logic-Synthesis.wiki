> Hi ,
>     Attached please find the related code. 
> Best,


> ----- 原始邮件 -----
> 发件人: "" <>
> 收件人: 
> 发送时间: 星期一, 2017年 2 月 06日 下午 1:42:59
> 主题: Re: 回复: Re: Help on some research work

> Hi :

> Well, thanks for all the reply. Any chance that I could take a look at your code? I'm especially interested in how to take care of the FFCs. 

> May I have a copy of your code?

> Please don't hesitate to reject if it is not convenient.

> Regards,



> ----- 原始邮件 -----
> 发件人: 
> 收件人: "" <>
> 发送时间: 星期日, 2017年 2 月 05日 下午 11:31:01
> 主题: 回复: Re: Help on some research work

> Hi ,

>        Yes. I need to manullay parse the output from VCS.

>        Besides, there not exist exponentially number of FFCs in real cases, at least from my experience. 
> You can find some benchmarks and find them by yourself. I think even for MFFCs with 50+ nodes,
> it won't take too much time to find all FFCs it contains.

> Best,




>  
> 发件人： 
> 发送时间： 2017-02-05 01:00
> 收件人： 
> 主题： Re: 回复: Re: Help on some research work
> Hi :
>  
> So you need to manually parse the output from VCS?
>  
> And I why many FFCs are the same doesn't make a problem?
> Since you are looking for them by number of nodes there shouldn't be identical ones....
> Since I may need to employ this algorithm on MFFCs with 50+ nodes so the complexity problem is quite
> important...
>  
> Regards,
>  

>  
> ----- 原始邮件 -----
> 发件人: 
> 收件人: "" <>
> 发送时间: 星期六, 2017年 2 月 04日 上午 4:45:34
> 主题: 回复: Re: Help on some research work
>  
> Hi ,
>  
>         You can write verilog file and testbench file in your C++ code and call VCS with its commands also 
> in your code. The input data is generated randomly, which is realized by your verilog file. Running one
> simulation usually takes 10^-2 to 10^-1 seconds for small and medium size circuits.
>  
>        As for FFCs, this algorithm actually runs quite fast. The time complexity is not exponentional because
> you will find many FFCs are the same. The size of MFFC varies much for different circuits. Usually, an MFFC
> could contain 5-15 nodes, as I remember.
>  
> Best regards,

>  
>  

> 发件人： 
> 发送时间： 2017-02-04 16:38
> 收件人： 
> 主题： Re: 回复: Help on some research work
> Hi :
> Thanks for the prompt reply.
> I have a few further questions. I understands that your workflow involves VCS, but how do you integrate the system? 
> I.e how do you generate the tests at first? How do you collect the data? Does VCS has a library version or you have to parse it by file I/O?
> How long does it take typically?
> About the FFCs, it seems that this algorithm can run pretty slow, because obviously it runs in exponential time, did you do any optimization? 
> How large is the typical size of the MFFC in question?
> Best Regards,

> ----- 原始邮件 -----
> 发件人: 
> 收件人: "" <>
> 发送时间: 星期五, 2017年 2 月 03日 下午 11:47:14
> 主题: 回复: Help on some research work
> Dear ,
>        About "profiling" a circuit, are you referring to find the signal probability of a node in a circuit? If yes,
> this problem can be solved by running random simulation on the circuit. The tool I use is Synopsys VCS.
> You can download the installation files online. Also, you can find related tutorials of VCS online and study
> them first. If you have further questions, please feel free to ask.
>        About finding FFCs in a circuit, I designed an algorithm by myself. The algorithm is that I first find the 
> MFFC, i.e., the maximum FFC first. Then, within the MFFC, I find all FFCs in the order of the number of nodes
> an FFC contains. For example, the FFC containing only one node is the root node itself. The FFCs containing
> two nodes include the root node and one of its fanin node in the MFFC. To sum up, the way I find FFCs is
> recursive. My code looks rather complex right now. If you need to refer to my code, you can come to my office
> after I come back to school. I will explain it to you then.
> Best regards,


> 发件人： 
> 发送时间： 2017-02-03 13:01
> 收件人： 
> 主题： Help on some research work
> Dear :
> I'm , an undergraduate student working with Dr. Qian on approximate logical synthesis.
> I understand that you are very experienced in this field. Currently I met some problems, it would be fantastic if you could provide some help.
> First of all, I understand in some applications you need to "profile" a circuit, meaning finding out what's odd of a node to be 1 or 0 in a circuit.
> How did you do that? What tools did you do? What's the work flow? How long does one profiling take? And how did you use the result?
> Secondly, I'm trying to find FFCs in a circuit, I'm particularly interested in finding FFCs with # of inputs between a given range. I heard from Dr. Qian that you have already implemented some with similar function? What method did you use? Can you maybe provide some sample code?
> Many thanks!
> Regards

> -- 


> SID:
> Michigan-Shanghai Jiao Tong University Joint Institute
> Shanghai Jiao Tong university

> Email: