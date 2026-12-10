# Changelog of DevPatterns_fixed.ipynb: 
- moved settings code cell to the top after imports
- changed default index input of the function "ask_for_path" to -1
- Deleted cell with single code line "'label1' in log[0].attributes"
- In the XXX function changed "path = (os.getcwd() + '/Evaluation')" to "path = (os.getcwd())" due to different folder structure

# Reproducability Results:
"Our approach yields a set of contextualized process-level deviations PDopt per trace. When presenting the results to a user, we verbalize PDopt using a standard template for each pattern in order to make it easier to interpret. In our running example, our approach then yields the output in Fig. 7." → This type of user friendly output could not be found

"Table 3: Discovered process-level deviations for deviating variants in BPIC 12A" → Table can be partly reconstructed but higher-level process level deviations could not be found

# During the preparation of this work, the authors used:
- ChatGPT in order to find out which package version to install
- ChatGPT in order to create code statements to hide warnings 
After using this tool/service, the authors reviewed and edited the content as needed and take full responsibility for the content of the work.

# Instructions to set up a conda environment:
1. conda create -n bi2 python=3.9 notebook ipykernel
2. conda activate bi2
3. python -m ipykernel install --user --name bi2 --display-name "Python (bi2)"
4. python -m pip install -r requirements.txt
5. cd into folder with notebook
6. jupyter notebook
7. select bi2 kernel
8. After you are done: conda deactivate
