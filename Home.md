# Human-object interaction events learning.

After cloning the repository, you should create a directory **logs** to store log files.

The version of learning code that we reported in the paper is **learning5.py**. You could try other versions if you want.

# Prerequisite


# Descriptions


# Run

Here is how you can replicate the experiments.

`python learning5.py train`

This would produce a directory named > logs/run_[year]_[month]_[date]_[hour]_[minute]_[second] with the following structure:

```
logs/run_[year]_[month]_[date]_[hour]_[minute]_[second]
├── checkpoint
├── learning5.py
├── logs.log
├── model.ckpt
└── model.ckpt.meta
```

After that you can reuse the trained model at model.ckpt to rerun the test:

`python learning5.py test PATH_TO_MODEL_FILE`

# License

The code and the data is released under the GNU General Public License