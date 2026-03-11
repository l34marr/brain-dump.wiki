```
# ./diagnostics.sh --type local --host 10.25.10.151 -u elastic -p --bypassDiagVerify --ssl --noVerify
Using /home/mdpuser/elasticsearch-8.19.5/jdk/bin/java as Java Runtime
Using -Xms2g -Xmx2g  for options.
2026-03-11T05:40:53.733283340Z main ERROR Unable to locate appender "diag" for logger config "root"
Processing diagnosticInputs...
Elasticsearch user password: ********

Creating temp directory: /root/diagnostics-9.3.1/local-diagnostics
Configuring log file.
Diagnostic logger reconfigured for inclusion into archive
Getting Elasticsearch Version.
Checking the supplied hostname against the node information retrieved to verify location. This may take some time.
Results written to: /root/diagnostics-9.3.1/local-diagnostics/cat/cat_aliases.txt
Results written to: /root/diagnostics-9.3.1/local-diagnostics/cat/cat_allocation.txt
Results written to: /root/diagnostics-9.3.1/local-diagnostics/cat/cat_count.txt
Results written to: /root/diagnostics-9.3.1/local-diagnostics/cat/cat_fielddata.txt
Results written to: /root/diagnostics-9.3.1/local-diagnostics/cat/cat_health.txt
Results written to: /root/diagnostics-9.3.1/local-diagnostics/cat/cat_indices.txt
Results written to: /root/diagnostics-9.3.1/local-diagnostics/cat/cat_master.txt
Results written to: /root/diagnostics-9.3.1/local-diagnostics/cat/cat_nodeattrs.txt
Results written to: /root/diagnostics-9.3.1/local-diagnostics/cat/cat_nodes.txt
Results written to: /root/diagnostics-9.3.1/local-diagnostics/cat/cat_pending_tasks.txt
Results written to: /root/diagnostics-9.3.1/local-diagnostics/cat/cat_recovery.txt
Results written to: /root/diagnostics-9.3.1/local-diagnostics/cat/cat_repositories.txt
Results written to: /root/diagnostics-9.3.1/local-diagnostics/cat/cat_segments.txt
Results written to: /root/diagnostics-9.3.1/local-diagnostics/cat/cat_shards.txt
Results written to: /root/diagnostics-9.3.1/local-diagnostics/cat/cat_templates.txt
Results written to: /root/diagnostics-9.3.1/local-diagnostics/cat/cat_thread_pool.txt
Results written to: /root/diagnostics-9.3.1/local-diagnostics/nodes_hot_threads.txt
Results written to: /root/diagnostics-9.3.1/local-diagnostics/alias.json
Results written to: /root/diagnostics-9.3.1/local-diagnostics/allocation.json
allocation_explain   /_cluster/allocation/explain  failed. Bypassing
See archived diagnostics.log for more detail. Status: 400  Reason: Bad Request. Rejected
allocation_explain_disk   /_cluster/allocation/explain?include_disk_info=true  failed. Bypassing
See archived diagnostics.log for more detail. Status: 400  Reason: Bad Request. Rejected
Results written to: /root/diagnostics-9.3.1/local-diagnostics/component_templates.json
Results written to: /root/diagnostics-9.3.1/local-diagnostics/count.json
Results written to: /root/diagnostics-9.3.1/local-diagnostics/cluster_health.json
Results written to: /root/diagnostics-9.3.1/local-diagnostics/cluster_pending_tasks.json
Results written to: /root/diagnostics-9.3.1/local-diagnostics/cluster_settings.json
Results written to: /root/diagnostics-9.3.1/local-diagnostics/cluster_settings_defaults.json
Results written to: /root/diagnostics-9.3.1/local-diagnostics/cluster_state.json
Results written to: /root/diagnostics-9.3.1/local-diagnostics/cluster_stats.json
Results written to: /root/diagnostics-9.3.1/local-diagnostics/dangling_indices.json
Results written to: /root/diagnostics-9.3.1/local-diagnostics/fielddata.json
Results written to: /root/diagnostics-9.3.1/local-diagnostics/fielddata_stats.json
Results written to: /root/diagnostics-9.3.1/local-diagnostics/geoip_stats.json
Results written to: /root/diagnostics-9.3.1/local-diagnostics/index_templates.json
Results written to: /root/diagnostics-9.3.1/local-diagnostics/indices.json
Results written to: /root/diagnostics-9.3.1/local-diagnostics/indices_stats.json
Results written to: /root/diagnostics-9.3.1/local-diagnostics/internal_health.json
Results written to: /root/diagnostics-9.3.1/local-diagnostics/internal_desired_balance.json
Results written to: /root/diagnostics-9.3.1/local-diagnostics/licenses.json
Results written to: /root/diagnostics-9.3.1/local-diagnostics/mapping.json
Results written to: /root/diagnostics-9.3.1/local-diagnostics/master.json
Results written to: /root/diagnostics-9.3.1/local-diagnostics/nodes.json
Results written to: /root/diagnostics-9.3.1/local-diagnostics/nodes_short.json
Results written to: /root/diagnostics-9.3.1/local-diagnostics/nodes_stats.json
Results written to: /root/diagnostics-9.3.1/local-diagnostics/nodes_usage.json
Results written to: /root/diagnostics-9.3.1/local-diagnostics/pipelines.json
Results written to: /root/diagnostics-9.3.1/local-diagnostics/plugins.json
Results written to: /root/diagnostics-9.3.1/local-diagnostics/recovery.json
Results written to: /root/diagnostics-9.3.1/local-diagnostics/remote_cluster_info.json
Results written to: /root/diagnostics-9.3.1/local-diagnostics/repositories.json
Results written to: /root/diagnostics-9.3.1/local-diagnostics/segments.json
Results written to: /root/diagnostics-9.3.1/local-diagnostics/settings.json
Results written to: /root/diagnostics-9.3.1/local-diagnostics/shard_stores.json
Results written to: /root/diagnostics-9.3.1/local-diagnostics/shards.json
Results written to: /root/diagnostics-9.3.1/local-diagnostics/snapshot.json
Results written to: /root/diagnostics-9.3.1/local-diagnostics/ssl_certs.json
Results written to: /root/diagnostics-9.3.1/local-diagnostics/tasks.json
Results written to: /root/diagnostics-9.3.1/local-diagnostics/templates.json
Results written to: /root/diagnostics-9.3.1/local-diagnostics/version.json
Results written to: /root/diagnostics-9.3.1/local-diagnostics/commercial/autoscaling_capacity.json
Results written to: /root/diagnostics-9.3.1/local-diagnostics/commercial/ccr_autofollow_patterns.json
Results written to: /root/diagnostics-9.3.1/local-diagnostics/commercial/ccr_follower_info.json
Results written to: /root/diagnostics-9.3.1/local-diagnostics/commercial/ccr_stats.json
Results written to: /root/diagnostics-9.3.1/local-diagnostics/commercial/enrich_policies.json
Results written to: /root/diagnostics-9.3.1/local-diagnostics/commercial/enrich_stats.json
Results written to: /root/diagnostics-9.3.1/local-diagnostics/commercial/ilm_explain.json
Results written to: /root/diagnostics-9.3.1/local-diagnostics/commercial/ilm_explain_only_errors.json
Results written to: /root/diagnostics-9.3.1/local-diagnostics/commercial/ilm_policies.json
Results written to: /root/diagnostics-9.3.1/local-diagnostics/commercial/ilm_status.json
Results written to: /root/diagnostics-9.3.1/local-diagnostics/commercial/logstash_pipeline.json
Results written to: /root/diagnostics-9.3.1/local-diagnostics/commercial/ml_anomaly_detectors.json
Results written to: /root/diagnostics-9.3.1/local-diagnostics/commercial/ml_datafeeds.json
Results written to: /root/diagnostics-9.3.1/local-diagnostics/commercial/ml_datafeeds_stats.json
Results written to: /root/diagnostics-9.3.1/local-diagnostics/commercial/ml_dataframe.json
Results written to: /root/diagnostics-9.3.1/local-diagnostics/commercial/ml_dataframe_stats.json
Results written to: /root/diagnostics-9.3.1/local-diagnostics/commercial/ml_info.json
Results written to: /root/diagnostics-9.3.1/local-diagnostics/commercial/ml_memory_stats.json
Results written to: /root/diagnostics-9.3.1/local-diagnostics/commercial/ml_stats.json
Results written to: /root/diagnostics-9.3.1/local-diagnostics/commercial/ml_trained_models.json
Results written to: /root/diagnostics-9.3.1/local-diagnostics/commercial/ml_trained_models_stats.json
Results written to: /root/diagnostics-9.3.1/local-diagnostics/commercial/nodes_shutdown_status.json
Results written to: /root/diagnostics-9.3.1/local-diagnostics/commercial/profiling_status.json
Results written to: /root/diagnostics-9.3.1/local-diagnostics/commercial/rollup_jobs.json
Results written to: /root/diagnostics-9.3.1/local-diagnostics/commercial/rollup_caps.json
Results written to: /root/diagnostics-9.3.1/local-diagnostics/commercial/rollup_index_caps.json
Results written to: /root/diagnostics-9.3.1/local-diagnostics/commercial/searchable_snapshots_cache_stats.json
searchable_snapshots_stats   /_searchable_snapshots/stats?human  failed. Bypassing
See archived diagnostics.log for more detail. Status: 404  Reason: Endpoint does not exist.
Results written to: /root/diagnostics-9.3.1/local-diagnostics/commercial/security_priv.json
Results written to: /root/diagnostics-9.3.1/local-diagnostics/commercial/security_roles.json
Results written to: /root/diagnostics-9.3.1/local-diagnostics/commercial/security_role_mappings.json
Results written to: /root/diagnostics-9.3.1/local-diagnostics/commercial/security_users.json
Results written to: /root/diagnostics-9.3.1/local-diagnostics/commercial/slm_policies.json
Results written to: /root/diagnostics-9.3.1/local-diagnostics/commercial/slm_stats.json
Results written to: /root/diagnostics-9.3.1/local-diagnostics/commercial/slm_status.json
Results written to: /root/diagnostics-9.3.1/local-diagnostics/commercial/transform.json
Results written to: /root/diagnostics-9.3.1/local-diagnostics/commercial/transform_stats.json
Results written to: /root/diagnostics-9.3.1/local-diagnostics/commercial/transform_basic_stats.json
Results written to: /root/diagnostics-9.3.1/local-diagnostics/commercial/transform_node_stats.json
Results written to: /root/diagnostics-9.3.1/local-diagnostics/commercial/watcher_stats.json
Results written to: /root/diagnostics-9.3.1/local-diagnostics/commercial/watcher_stack.json
Results written to: /root/diagnostics-9.3.1/local-diagnostics/commercial/xpack.json
Results written to: /root/diagnostics-9.3.1/local-diagnostics/commercial/data_stream.json
Writing to /root/diagnostics-9.3.1/local-diagnostics/syscalls/top.txt
Writing to /root/diagnostics-9.3.1/local-diagnostics/syscalls/netstat.txt
Writing to /root/diagnostics-9.3.1/local-diagnostics/syscalls/ss.txt
Writing to /root/diagnostics-9.3.1/local-diagnostics/syscalls/process-list.txt
Writing to /root/diagnostics-9.3.1/local-diagnostics/syscalls/top_threads.txt
Writing to /root/diagnostics-9.3.1/local-diagnostics/syscalls/uname.txt
Writing to /root/diagnostics-9.3.1/local-diagnostics/syscalls/cpu.txt
Writing to /root/diagnostics-9.3.1/local-diagnostics/syscalls/iostat.txt
Writing to /root/diagnostics-9.3.1/local-diagnostics/syscalls/sar.txt
Writing to /root/diagnostics-9.3.1/local-diagnostics/syscalls/sysctl.txt
Writing to /root/diagnostics-9.3.1/local-diagnostics/syscalls/dmesg.txt
Writing to /root/diagnostics-9.3.1/local-diagnostics/syscalls/dmesg_t.txt
Writing to /root/diagnostics-9.3.1/local-diagnostics/syscalls/huge_pages.txt
Writing to /root/diagnostics-9.3.1/local-diagnostics/syscalls/cpu_governor.txt
Writing to /root/diagnostics-9.3.1/local-diagnostics/syscalls/limits.txt
Writing to /root/diagnostics-9.3.1/local-diagnostics/syscalls/proc-limit.txt
Writing to /root/diagnostics-9.3.1/local-diagnostics/syscalls/readahead.txt
First set of system calls executed.
Java Home installation at: /home/mdpuser/elasticsearch-8.19.5/jdk
Writing to /root/diagnostics-9.3.1/local-diagnostics/syscalls/elastic-java.txt
Writing to /root/diagnostics-9.3.1/local-diagnostics/syscalls/jps.txt
Writing to /root/diagnostics-9.3.1/local-diagnostics/syscalls/jstack.txt
Writing to /root/diagnostics-9.3.1/local-diagnostics/syscalls/javac.txt
WARNING: A restricted method in java.lang.System has been called
WARNING: java.lang.System::load has been called by com.sun.jna.Native in an unnamed module (file:/root/diagnostics-9.3.1/lib/jna-5.6.0.jar)
WARNING: Use --enable-native-access=ALL-UNNAMED to avoid a warning for callers in this module
WARNING: Restricted methods will be blocked in a future release unless native access is enabled

Writing legacy [manifest.json].
Writing [diagnostic_manifest.json].
Closing loggers.
Archiving diagnostic results.
Archive: /root/diagnostics-9.3.1/local-diagnostics-20260311-054110.zip was created
Deleted directory: /root/diagnostics-9.3.1/local-diagnostics.
```