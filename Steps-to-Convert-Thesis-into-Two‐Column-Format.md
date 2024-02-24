## Replace Chapters and Section Titles
The IEEE template does not support `\chapter` command


## Replace Subfigures
Since the IEEE template does not support `\subfigure` command, we need to replace it with `subfloat`.

Find
```regex
\\begin{subfigure}\{.*\}[.\r\n \\\s\w]*\\includegraphics\[(?P<size>.*)\]\{(?P<fig_path>.*)\}[.\r\n \\\s\w]*\\caption\{(?P<caption>.*)\}[.\r\n \\\s\w]*\\label\{(?P<label>.*)\}[.\r\n \\\s\w]*\\end\{subfigure\}
```

Substitutions
```regex
\\subfloat[${caption}\\label{${label}}]{%\n        \\includegraphics[${size}]{${fig_path}}}
```

Example:
```tex
\begin{figure}[htbp]
    \begin{subfigure}{.45\columnwidth}
        \centering
        \includegraphics[width=1.0\linewidth]{exp/setup/A4_inc_system_top.jpg}
        \caption{The A4-\textit{Inc} team system.}
        \label{fig:exp:setup:a4_inc}
    \end{subfigure}%
    \hfill
    \begin{subfigure}{.48\columnwidth}
        \centering
        \includegraphics[width=1.0\linewidth]{exp/setup/A4_inc_system_rviz.jpg}
        \caption{The A4-\textit{Inc} team system in Rviz.}
        \label{fig:exp:setup:a4_inc_rviz}
    \end{subfigure}%
    \caption{The hardware system and the coordinates of modules.}
    \label{fig:exp:setup:hardware}
\end{figure}
```

Result:
```tex
\begin{figure}[htbp]
    \subfloat[The A4-\textit{Inc} team system.\label{fig:exp:setup:a4_inc}]{%
        \includegraphics[width=1.0\linewidth]{exp/setup/A4_inc_system_top.jpg}}%
    \hfill
    \subfloat[The A4-\textit{Inc} team system in Rviz.\label{fig:exp:setup:a4_inc_rviz}]{%
        \includegraphics[width=1.0\linewidth]{exp/setup/A4_inc_system_rviz.jpg}}%
    \caption{The hardware system and the coordinates of modules.}
    \label{fig:exp:setup:hardware}
\end{figure}
```