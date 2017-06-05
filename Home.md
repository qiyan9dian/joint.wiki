Welcome to the joint wiki!

You can use the maven deploy plugin for that. It has a goal for deploying a single file to any repository. For the jar itself:

mvn deploy:deploy-file \
    -DgroupId=com.yourname.jgoodies \
    -DartifactId=jgoodies-forms \
    -Dversion=1.50 \
    -Dfile=/path/to/jgoodies-1.50.jar \
    -Dpackaging=jar \
    -Durl=file://path/to/your/local/repository 

For the sources:

mvn deploy:deploy-file \
    -DgroupId=com.yourname.jgoodies \
    -DartifactId=jgoodies-forms \
    -Dversion=1.50 \
    -Dfile=/path/to/jgoodies-sources.jar \
    -Dpackaging=jar \
    -Durl=file://path/to/your/local/repository \
    -Dclassifier=sources

For the javadoc:

mvn deploy:deploy-file \
    -DgroupId=com.yourname.jgoodies \
    -DartifactId=jgoodies-forms \
    -Dversion=1.50 \
    -Dfile=/path/to/jgoodies-javadoc.jar \
    -Dpackaging=jar \
    -Durl=file://path/to/your/local/repository \
    -Dclassifier=javadoc

Note that this will generate a standard POM, so you won't have the dependencies of JGoodies (if any) pulled automatically but have to specify them manually in your project.


## Jackson Deserialization  example
<pre >
// 将Json字符串反序列化到detailViews和hierarchyMembers，去掉没有权限的明细视图。
        JsonParser jp = JsonUtils.createJsonParser(detailQueryJson);
        try
        {
            jp.nextToken();
            while (jp.nextToken() != JsonToken.END_OBJECT)
            {
                String fieldname = jp.getCurrentName();
                jp.nextToken();
                if (fieldname.equals("detailViews"))
                {
                    List<DetailView> detailViews = new ArrayList<DetailView>();
                    List<String> mdvNames = new ArrayList<String>();
                    // 前台修改了明细视图的名称却未刷新主题和明细视图列表，
                    // 此类未同步的明细视图名称需要在此处检验并给出错误提示。
                    List<String> notSyncMDVNames = new ArrayList<String>();
                    while (jp.nextToken() != JsonToken.END_ARRAY)
                    {
                        DetailView view = MAPPER.readValue(jp, DetailView.class);
                        /*
                         * BeanPredicate mdvPredicate = new BeanPredicate("name", new EqualPredicate(view.getName())); 
// 在所有有权限的元数据属性视图中（根据名称）没有找到这个元数据属性视图 
                           if (CollectionUtils.find(authMDVs, mdvPredicate) == null) { 
// 校验前台传入的属性视图是否都存在，如果有某个不存在，说明元数据明细视图发生变化，提示用户刷新主题树 throw new QueryException(QueryException.ERROR_CODE_DETAIL_VIEW_PARSE, "schema: " +
                         * schema.getName(), view.getName()); }
                         */
                        notSyncMDVNames.add(view.getName());

                        // 前面的逻辑是为了在判断权限之前使用错误给出提示
                        if (authorizeMetaService.authorizeMetaDetailView(schema.getName(), view.getName()))
                        {
                            detailViews.add(view);
                            mdvNames.add(view.getName());
                        }
                    }

                    if (authMDVs != null)
                    {
                        for (MetaDetailView detailView : authMDVs)
                        {
                            notSyncMDVNames.remove(detailView.getName());
                        }
                    }
                    // 校验前台传入的属性视图是否都存在，如果有某个不存在，说明元数据明细视图发生变化，提示用户刷新主题树
                    if (!notSyncMDVNames.isEmpty())
                    {
                        throw new QueryException(QueryException.ERROR_CODE_DETAIL_VIEW_PARSE, "schema: "
                                + schema.getName(), StringUtils.join(notSyncMDVNames.toArray(), ","));
                    }
                    setDetailViews(detailViews);
                    setMdvNames(mdvNames);
                }
                else if (fieldname.equals("dimFilter"))
                {
                    // 前台传入的维度过滤中的成员都是已经处理过，当前用户有权限的成员。
                    Map<String, Set<String>> hierUNameMemberUnames = MAPPER.readValue(jp,
                            new TypeReference<HashMap<String, Set<String>>>()
                            {
                            });
                    setHunMemberUnames(hierUNameMemberUnames);
                }
                else if (fieldname.equals("extAttrs"))
                {
                    ExtAttribute[] extAttrs = MAPPER.readValue(jp, ExtAttribute[].class);
                    setExtAttrs(extAttrs);
                }
                else if (fieldname.equals("ppkAttrName"))
                {
                    // ppkAttrName = jp.getText();
                    setPpkAttrName(jp.getText());
                }
                else if (fieldname.equals("orderBy"))
                {
                    // orderBy = jp.getText();
                    setOrderBy(jp.getText());
                }
                else if (fieldname.equals("ascOrDesc"))
                {
                    // ascOrDesc = jp.getText();
                    setAscOrDesc(jp.getText());
                }
                else if (fieldname.equals("isCountAll"))
                {
                    // isCountAll = jp.getBooleanValue();
                    setCountAll(jp.getBooleanValue());
                }
                else if (fieldname.equals("subtotals"))
                {
                    Subtotal subtotal = MAPPER.readValue(jp, Subtotal.class);
                    isSubtotal = !subtotal.getCategoryFields().isEmpty() && !subtotal.getSummarizedItems().isEmpty();
                    setSubtotal(subtotal);
                }
            }

            initMetaDetail();
        }
        finally
        {
            jp.close();
        }

</pre>