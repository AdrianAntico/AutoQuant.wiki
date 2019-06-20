**RemixAutoML - function names with () at the end are complete; otherwise they are on the roadmap**

* * *
**     ****   ****                                   **

# **EDA Tools**

1. **Column-Based Evaluation**

    ProblematicFeatures()

2. **Row-Based Evaluation**

    ProblematicRecords()

    AutoSummaryAnalysis

3. **Text-Based Evaluation**

    AutoWordFreq()

4. **Time-Based Evaluation**

    AutoTrendAnalysis

# **Feature Engineering Tools**

5. **Row-Based Information Extraction**

    GDL_Feature_Engineering()

    FAST_GDL_Feature_Engineering()

    DT_GDL_Feature_Engineering()

    Scoring_GDL_Feature_Engineering()

    AutoDataPartition()
    
6. **Column-Based Information Extraction**

    ModelDataPrep()

    DummifyDT()

    AutoRecomDataCreate()

    CreateCalendarVariables()

    AutoTransformationCreate()

    AutoTransformationScore()

    CardinalityReduction - group rare levels, statistical tests to combine, muliclass-model-based using other surrounding features / eliminate unpredictable levels

    
7. **Text-Based Column Extraction**

    AutoWord2VecModeler()

    AutoTopicModeler

# **Unsupervised Learning Tools**

8. **Row-Based**

    AutoKMeans()

    AutoIsolationForest - see ProblematicRecords() in EDA - maybe it belongs here?

    AutoGraphNetworks

9. **Column-Based**

    AutoHierarchicalClustering

    AutoPCA

    AutoGLRM

10. **Autonomous Anomaly Detection**

    ResidualOutliers()

    GenTSAnomVars()

    AutoH2OAnomalyDetection

    Google Anom Detection: https://support.google.com/analytics/answer/7507748

# **Supervised Learning Tools**

11. **CPU-Based**

    AutoH2OModeler()

    AutoH2OScoring()

    AutoH2oGBMRegression()

    AutoH2oDFRRegression()

    AutoH2oGBMClassifier()

    AutoH2oDFRClassifier()

    AutoH2oGBMMultiClass()

    AutoH2oDFRMultiClass()

    AutoTS()
    
    AutoNLS()

    AutoRecommender()

    AutoRecommenderScoring()

    AutoH2oGBMCARMA

    AutoH2oDRFCARMA

    AutoH2oGBMHurdleModel

    AutoH2oDRFHurdleModel

    AutoRFMT

    AutoAttribution

12. **GPU-Based**

    AutoCatBoostRegression()

    AutoCatBoostClassifier()

    AutoCatBoostMultiClass()

    AutoCatBoostHurdleModel()

    AutoXGBoostRegression()

    AutoXGBoostClassifier()

    AutoXGBoostMultiClass()

    AutoCatBoostCARMA()

    AutoXGBoostCARMA

    AutoXGBoostHurdleModel

Scoring Functions
    AutoH2OScoring()
    AutoH2oMLScoring()
    AutoCatBoostScoring()
    AutoXGBoostScoring()
    
# **Model Evaluation**

13. **Performance-Based Measurement**

    EvalPlot()

14. **Post-Model-Based Optimization**

    threshOptim()

    RedYellowGreen()

    CollapsedGibbsSampler - uncertainty modeling simulation

# **Model Interpretation**

15. **Aggregate-Based**

    ParDepCalPlots()

16. **Records-Based**

    AutoLIME

    AutoReasonCodes

    AutoInfluentialPoints

# **Inference Tools**

17. **AB Testing**

    AutoParametricTesting

    AutoNonParametricTesting

    AutoSampleSizeAndPower

    AutoBandit

18. **Experimental Design**

    AutoVarianceInjection

19. **Explanatory Modeling Checks**

    AutoAssumptionTesting

# **Visualization and GUI Tools**

20. **Formatting**

    ChartTheme()

    RemixTheme()

    multiPlot()
