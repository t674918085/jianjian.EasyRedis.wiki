Welcome to the jianjian.EasyRedis wiki!

 services.AddJianjianRedisCache(option =>
            {
                option.Database = 3;
                option.Endpoints.Add(new JianJian.EasyRedis.Base.ServerEndPoint("121.40.109.112", 6000));
                
            });
