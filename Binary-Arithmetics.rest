Table of instruction example of all Binary Arithmetics instructions. 

| __Animals__ | __Sports__ | __Fruits__ |
|-------------|------------|------------|
| Cat         | Soccer     | Apple      |
| Dog         | Basketball | Orange     |

/***
\begin{table}[]
    \begin{tabular}{p{2.2cm}p{4cm}p{7.3cm}}
    \hline
    % should "type" be removed? (just the header label)
    \textbf{Type} & \textbf{Instruction Example}   &  \textbf{Explanation}\\ \hline 
    \textbf{\textit{Binary}}
        & addi  r1  = r0,  20   & Sets register r1 equal to 20.\\
    \textbf{\textit{Arithmetics}}
        & and   r2  = r30, r10  & Sets register r2 equal to the bitwise AND of r30 and r10.\\ 
        & nor   r10 = r1, 10    & Sets register r10 equal to the bitwise NOR of r1 and 10.\\
        & or    r5 = r1, r2     & Sets register r5 equal to the bitwise OR of r1 and r2.\\
        & shadd r8 = r15, r3    & Sets register r8 equal to the addition of r3 and r15, where r15 is shifted once to the left.\\
        & shadd2 r9 = r15, r3   & Sets register r9 equal to the addition of r3 and r15, where r15 is shifted twice to the left.\\
        & sli   r11 = r3, 3     & Sets register r11 equal to the leftward shift of 3 of the content in r3.\\
        & sr    r12 = r4, 2     & Sets register r12 equal to the rightward shift of 2 of the content in r4.\\
        & sra   r13 = r6, 2     & Sets register r13 equal to the rightward unsigned shift of 2 of the content in r6.  \\
        & sub   r22 = r22, r1    & The content of r22 is decreased by the content stored in r1.\\ \hline
    \end{tabular}
\end{table}
***/