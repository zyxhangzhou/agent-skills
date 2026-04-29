# 建表语句模板
```
CREATE TABLE `viewer_point_history` (
  `id` varchar(64) NOT NULL COMMENT '主键',
  `user_id` varchar(64) NOT NULL COMMENT '用户id',
  `viewer_id` varchar(64) NOT NULL COMMENT '观众ID',
  `point` int(10) unsigned NOT NULL DEFAULT '0' COMMENT '积分',
  `operation_type` varchar(32) NOT NULL COMMENT '操作类型（发放，核销，过期）',
  `operation_user_id` varchar(64) NOT NULL COMMENT '操作人',
  `operation_ip` varchar(64) DEFAULT NULL COMMENT '操作者ip',
  `business_source` varchar(32) NOT NULL COMMENT '业务来源（（签到、在线时长）；核销积分、手动发放积分时为空）',
  `description` varchar(128) NOT NULL COMMENT '描述、原因',
  `status` varchar(32) NOT NULL COMMENT '状态',
  `create_time` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
  `update_time` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '更新时间',
  PRIMARY KEY (`id`),
  KEY `idx_user_id_create_time` (`user_id`,`create_time`),
  KEY `idx_viewer_id_create_time` (`user_id`,`viewer_id`,`create_time`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COMMENT='观众积分明细表';

CREATE TABLE `viewer_point_history_statistics` (
  `id` bigint(20) NOT NULL AUTO_INCREMENT COMMENT '主键',
  `user_id` varchar(64) NOT NULL COMMENT '用户id',
  `viewer_id` varchar(64) NOT NULL COMMENT '观众ID',
  `year_month` varchar(7) NOT NULL COMMENT '月份YYYY-MM',
  `total_point_earned` bigint(20) unsigned NOT NULL DEFAULT '0' COMMENT '累计获取积分',
  `total_point_spent` bigint(20) unsigned NOT NULL DEFAULT '0' COMMENT '累计消耗积分',
  `total_point_expired` bigint(20) unsigned NOT NULL DEFAULT '0' COMMENT '累计过期积分',
  `create_time` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
  `update_time` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '更新时间',
  PRIMARY KEY (`id`),
  KEY `idx_user_id_viewer_id_year_month` (`user_id`,`viewer_id`,`year_month`)
) ENGINE=InnoDB AUTO_INCREMENT=710 DEFAULT CHARSET=utf8mb4 COMMENT='观众积分统计表';


CREATE TABLE `viewer_point_history_user_statistics` (
  `id` bigint(20) NOT NULL AUTO_INCREMENT COMMENT '主键',
  `user_id` varchar(64) NOT NULL COMMENT '用户id',
  `year_month` varchar(7) NOT NULL COMMENT '月份YYYY-MM',
  `total_point_earned` bigint(20) unsigned NOT NULL DEFAULT '0' COMMENT '累计获取积分',
  `total_point_spent` bigint(20) unsigned NOT NULL DEFAULT '0' COMMENT '累计消耗积分',
  `total_point_expired` bigint(20) unsigned NOT NULL DEFAULT '0' COMMENT '累计过期积分',
  `create_time` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
  `update_time` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '更新时间',
  PRIMARY KEY (`id`),
  KEY `idx_user_id_year_month` (`user_id`,`year_month`)
) ENGINE=InnoDB AUTO_INCREMENT=30 DEFAULT CHARSET=utf8mb4 COMMENT='用户积分统计表';

CREATE TABLE `viewer_point_setting` (
  `id` bigint(20) NOT NULL AUTO_INCREMENT,
  `user_id` varchar(64) NOT NULL COMMENT '用户ID',
  `status` varchar(20) NOT NULL COMMENT '积分系统状态(Y/N)',
  `point_expire_time` datetime DEFAULT NULL COMMENT '积分过期时间(null时代表永久)',
  `create_time` datetime DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
  `update_time` datetime DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '更新时间',
  PRIMARY KEY (`id`),
  UNIQUE KEY `uniq_viewer_point_setting_user_id` (`user_id`)
) ENGINE=InnoDB AUTO_INCREMENT=310 DEFAULT CHARSET=utf8mb4 COMMENT='观众积分设置';

CREATE TABLE `viewer_point_setting_change_log` (
  `id` bigint(20) NOT NULL AUTO_INCREMENT COMMENT '自增ID',
  `user_id` varchar(64) NOT NULL COMMENT '用户ID',
  `operation_user_id` varchar(64) NOT NULL COMMENT '操作者id',
  `change_type` varchar(32) NOT NULL COMMENT '变更类型',
  `old_value` json NULL COMMENT '旧值',
  `new_value` json NULL COMMENT '新值',
  `create_time` datetime DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
  `update_time` datetime DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '更新时间',
  PRIMARY KEY (`id`)
) ENGINE=InnoDB AUTO_INCREMENT=257 DEFAULT CHARSET=utf8mb4 COMMENT='观众积分设置变更记录';