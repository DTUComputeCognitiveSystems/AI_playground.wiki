For running real time systems, we have in this project created a set of classes, which can run a real time loop while interacting with the other components of the project. The following describes how these classes work.  

# Real Time Backed
The 
​```mermaid
%% Example of sequence diagram
  sequenceDiagram
    Alice->>Bob: Hello Bob, how are you?
    alt is sick
    Bob->>Alice: Not so good :(
    else is well
    Bob->>Alice: Feeling fresh like a daisy
    end
    opt Extra response
    Bob->>Alice: Thanks for asking
    end
​```