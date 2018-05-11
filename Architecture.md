Depending on the [crawler we choose](Tech-Stack-Research#crawling), a different architecture will be required.

## streambased (StormCrawler)
- :+1: less coupled components
- :+1: highly efficient + scalable
- :+1: results available as they come in
- :-1: setup of this architecture could be tough

![Diagram Streaming](https://trello-attachments.s3.amazonaws.com/5aec31e04a454b5a6db87705/5aec6e134a86bc07102ba1d5/600859b9b22ef1f0229bdcfda1940827/architecture-stormcrawler.png)

- microservices (but not going wild with it)
- communication in backend via streams (separate message bus for decoupling)
- abstraction of external APIs within controller via generic classes
- all persistence in search index

`TODO: definition/description of message flow etcpp`

## batchmode (Nutch)
- :+1: just works
- :-1: results available after a job comes in -> requires a notification mechanism

![Diagram Batch](TODO)

`TODO: definition/description of message flow etcpp`
