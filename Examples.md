# Example methodology description

Both examples consider the following combinations of hyperparameters used for Bayesian network learning:

* K2 metric;
* K2 metric with gaussian mixtures (GMM);
* K2 metric with GMM and logit nodes;
* K2 with initial structure. 

All the examples are executed using cross-validation, the data is preproccesed as follows: 

~~~python
data.dropna(inplace=True)
data.reset_index(inplace=True, drop=True)

encoder = preprocessing.LabelEncoder()
discretizer = preprocessing.KBinsDiscretizer(n_bins=5, encode='ordinal', strategy='quantile')

p = pp.Preprocessor([('encoder', encoder), ('discretizer', discretizer)])

discretized_data, est = p.apply(train)
~~~

# Geological data example

## Data Description

The data set contains 9 variables with 442 samples. The target variable for prediction in the following example is 'Depth'. The variable is also used to visually evaluate sampling quality via distribution plot.

## Sampling and corresponding network structure

### K2 metric sampling example

To sample using K2 metric the following code can be used:

~~~python
train, validation = train_test_split(data, test_size=0.1)
bn = Nets.HybridBN(has_logit=False, use_mixture=False)
bn.add_nodes(info)
bn.add_edges(discretized_data,  scoring_function=('K2',K2Score))
bn.fit_parameters(train)
# prediction
val_pred = bn.predict(validation.iloc[:,:8], 5)
# sampling
sample = bn.sample(5000, parall_count=5)
~~~

<img width="353" alt="K2 geo" src="https://user-images.githubusercontent.com/86363785/188191005-45898257-ff57-4a5c-ba6c-1012c28e689e.png">

![k2](https://user-images.githubusercontent.com/86363785/188129119-dfa62b6d-b1fd-4e63-aa75-fb7aafba95a1.png)

### Sampling with K2 + GMM example

To sample using K2 with GMM the following code can be used:

~~~python
train, validation = train_test_split(data, test_size=0.1)
bn = Nets.HybridBN(has_logit=False, use_mixture=True)
bn.add_nodes(info)
bn.add_edges(discretized_data,  scoring_function=('K2',K2Score))
bn.fit_parameters(train)
# prediction
val_pred = bn.predict(validation.iloc[:,:8], 5)
# sampling
sample = bn.sample(5000, parall_count=5)
~~~

<img width="566" alt="K2 + GMM geo" src="https://user-images.githubusercontent.com/86363785/188191226-4c7c3e7a-d91a-4c43-81b5-39698c87c0b8.png">

![geo_k2_gmm](https://user-images.githubusercontent.com/86363785/188129748-ce239eb4-bbab-43f0-9d80-c92483f27613.png)

### Sampling with K2 + GMM + logit nodes example

To sample using K2 with GMM and logit nodes the following code can be used:

~~~python
train, validation = train_test_split(data, test_size=0.1)
bn = Nets.HybridBN(has_logit=True, use_mixture=True)
bn.add_nodes(info)
bn.add_edges(discretized_data,  scoring_function=('K2',K2Score))
bn.fit_parameters(train)
# prediction
val_pred = bn.predict(validation.iloc[:,:8], 5)
# sampling
sample = bn.sample(5000, parall_count=5)
~~~

<img width="637" alt="K2 + gmm + logit geo" src="https://user-images.githubusercontent.com/86363785/188191300-759aa54d-3d2e-4b50-80d5-7fa7347e557f.png">

![geo_k2_gmm_logit](https://user-images.githubusercontent.com/86363785/188129774-a3695199-776d-493f-8a9c-bf78125f03fb.png)

### K2 with initial structure sampling

To sample using K2 and initial structure the following code can be used:

~~~python
params = {'init_nodes': ['Tectonic regime', 'Period', 'Lithology', 'Structural setting', 'Gross','Netpay', 'Porosity','Permeability', 'Depth'],
        'init_edges':[('Period', 'Permeability'), ('Structural setting', 'Netpay'), ('Gross', 'Permeability')],}

train, validation = train_test_split(data, test_size=0.1)
bn = Nets.HybridBN(has_logit=True, use_mixture=True)
bn.add_nodes(info)
bn.add_edges(discretized_data,  scoring_function=('K2',K2Score), params=params)
bn.fit_parameters(train)
# prediction
val_pred = bn.predict(validation.iloc[:,:8], 5)
# sampling
sample = bn.sample(5000, parall_count=5)
~~~

<img width="489" alt="K2 + initial geo" src="https://user-images.githubusercontent.com/86363785/188191568-7d3d6ea5-3e41-458b-b472-321575080c93.png">

![geo_k2_expert](https://user-images.githubusercontent.com/86363785/188129863-b8777153-eb31-4e8f-b8bf-b87e7c959035.png)


# Social data example

## Data Description

The second example is similar to the previous one, but carried out on different data set. Social data set consists of 30000 anonymous bank records with 9 variables each, bayesian networks were learnt on a sample with 2000 records. The target variable is 'mean_tr' which is mean transaction of client. 

## Sampling 

The code used to sample from social data set is identical to the geological dataset.

### K2 metric sampling example

<img width="335" alt="K2 social" src="https://user-images.githubusercontent.com/86363785/188191646-df3db0d2-a3fb-44f5-b6ae-db821270c832.png">

![socio_k2](https://user-images.githubusercontent.com/86363785/188132481-2ae015e4-69a0-4025-84ef-c96aad6dd98e.png)


### Sampling with K2 + GMM example

<img width="445" alt="K2 + GMM social" src="https://user-images.githubusercontent.com/86363785/188191751-ef9521a5-e802-4f97-b2dd-5ad75fbece85.png">

![social_k2_gmm](https://user-images.githubusercontent.com/86363785/188132496-e49ebf7d-d603-406a-a199-8cbc3e3c256c.png)


### Sampling with K2 + GMM + logit nodes example

<img width="356" alt="K2 +GMM + logit social" src="https://user-images.githubusercontent.com/86363785/188191862-f7a4140d-adab-45cb-919e-649fa9616aee.png">

![social_k2_gmm_logit](https://user-images.githubusercontent.com/86363785/188132505-72b257f8-fb38-47b3-ad19-a670bd31c6d9.png)


### K2 with initial structure sampling

<img width="366" alt="K2 initial social" src="https://user-images.githubusercontent.com/86363785/188191934-ee92be5a-b662-45ef-bd89-c9372ce4dfae.png">

![socio_expert](https://user-images.githubusercontent.com/86363785/188132518-5d463979-3b9d-46b0-8cda-5cef791ec98c.png)

# Prediction MSE table for both examples 

| Hyperparameters combinations | Geological data MSE | Social data MSE |
|------------------------------|---------------------|-----------------|
| K2                           | 1014.59             | 6066.5          |
| K2 + GMM                     | 974.35              | 5149.5          |
| K2 + GMM + logit             | 1018.84             | 6657.93         |
| K2 + initial structure       | 1056.06             | 12506.47        |