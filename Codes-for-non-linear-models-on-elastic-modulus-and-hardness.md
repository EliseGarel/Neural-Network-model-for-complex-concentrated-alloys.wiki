## Modules 
First, the different modules used for main programs are described. 

### ``model_fit module``

This Python module contains a fonction that allows to create and train a regression model of which parameters are chosen previously.
It contains: 
``regression``: list of arguments must contain : 
- filename : allow to read the database file
- frac_train : training fraction of the database ( eg: 0.8)
- shape : input layer shape 
- input_list : header of the database columns containing the input data
- output_list : headers of the database columns containing the output data
- nb_layers : number of hidden layers
- list_neurones : number of neurones per hidden layers (eg : [5 , 10] is for a 2 layers networks with 5 and 10 neurones)
- output_neurones: number of outputs
- list_act: list of activation function for the different layers
- f_opt : optmisation function 
- crit_loss : loss criteria (eg: RMSE, MAE...)
- list_metrics: list of metrics for network evaluation
- nb_epochs: numper of epoches
- best_model_dir: directory in which the best model can be savec
- best_model_name: name of the .h5 file containing the best model 

It return the x and y values used fit train and test. The best model is saved in the best_model_dir directory. \ 

``regression`` calls ``get_model`` with the arguments: shape, nb_layers, list_neurones, output_neurones, list_act, f_opt, crit_loss, list_metrics. It return the neural network model.  

### ``pwk``
Originally developed by [Jean-Luc Parouty](https://gricad-gitlab.univ-grenoble-alpes.fr/talks/fidle) for displaying result of training and testing evaluations of a neural network

## Main programs

The main programs are given through notebooks in the repository, with the printed main results.
### ``Bets_network``

### ``Regression_databases``

The set of parameters for neural network model for the different databases are chosen by the user. The``regression`` function allows to save the best models for each set of data. The best models are then evaluated.  
