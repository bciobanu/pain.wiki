# Why we used Elixir

[Mandatory speech](https://www.youtube.com/watch?v=JvBT4XBdoUE)

## OPT, Beam VM
- Open Telecom Platform was designed to build telecom systems at Ericsson.
- OTP is a set of frameworks, principles, and patterns that guide and support the structure, design, implementation, and deployment of Erlang systems. 
- Processes are given a design pattern such as servers, finite state machines, event handlers or supervisors, all packaged in reusable libraries
    - These libraries have built-in support for debugging, software upgrade and generic error handling. 
    - They abstract and take care of all tricky edge cases which occur with concurrent programming, providing a solid and tried approach to problem-solving, making the code easier to understand and maintain, reducing maintenance costs and stopping developers from reinventing a square wheel.
- Supervision trees is how you impose structure to your Erlang programs.
    - The whole language is built with the purpose of taking crashes and failures, and making them so manageable it becomes possible to use them as a tool.
    - They start with a simple concept, a supervisor, whose only job is to start processes, look at them, and restart them when they fail.
    - When you structure Erlang programs, everything you feel is fragile and should be allowed to fail has to move deeper into the hierarchy, and what is stable and critical needs to be reliable is higher up.
        - On this note, consider how the Python code we run from Elixir to handle predictions did not handle the case when there were no images loaded in the model and would crash when uploading the first image, but Elixir handles this, restarts all Python programs and they handle loading all images from the folder, thus eventually loading the first image as well and ending up in a sane state. This behavior was discovered only days after successfully running the project in production.

- Who uses systems built on top of the Beam VM?
    - WhatsApp, 450 million active users, 70% of which were active on a daily basis
    - RabbitMQ, popular message oriented middleware
    - English National Health Service, 65 million record requests a day, 99.999% availability for over five years
    - Discord, [11 million* users](https://blog.discord.com/using-rust-to-scale-elixir-for-11-million-concurrent-users-c6f19fc029d3)
    - Games networking
        - Nintendo, 34 million consoles
        - Riot Games, [Messaging Service](https://technology.riotgames.com/news/riot-messaging-service) 

## Elixir
- Goodies
    - functional programming
    - pattern matching
    - hot code reloading
    - performance similar to Go [[1]](https://stressgrid.com/blog/benchmarking_go_vs_node_vs_elixir/) 
- Phoenix
    - server-side MVC framework
    - batteries included
        - Web sockets without needing to write any JS, [Phoenix LiveView](https://www.youtube.com/watch?v=8xJzHq8ru0M&app=desktop)
        - paired up with Ecto, a novel SQL framework
        - [Live Metrics](https://pain.azurewebsites.net/dashboard)

# Bibliography
- [Which companies are using Erlang, and why?](https://www.erlang-solutions.com/blog/which-companies-are-using-erlang-and-why-mytopdogstatus.html)
- [The Zen of Erlang](https://ferd.ca/the-zen-of-erlang.html)
- [Why am I interested in Elixir?](http://underjord.io/why-am-i-interested-in-elixir.html)