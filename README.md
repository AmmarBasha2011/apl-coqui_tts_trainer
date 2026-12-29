Last updated: 2026-12-11

# مكتبة coqui_tts_trainer للغة APL

مكتبة trainer للغة APL. كلمات عربية للغة APL تلف حزمة Python الحقيقية `trainer`.

## التثبيت

```
عمار مكتبة تحميل coqui_tts_trainer
```

أو من داخل مشروعك:

```apl
استورد trainer
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `trainer`، فلازم تكون متسطبة:

```
pip install coqui-tts-trainer
```

## الكلمات اللي بتضيفها

**213 عنصراً عربياً** (الدوال: 201، الثوابت: 12).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `ترينير_إعداد_ترينير_إعداد` | `trainer.config.TrainerConfig` | دالة |
| `ترينير_إعداد_ترينير_ارجس` | `trainer.config.TrainerArgs` | دالة |
| `ترينير_ترينير_ترينير` | `trainer.trainer.Trainer` | دالة |
| `ترينير_ترينير_ترينير_بروفيل_فيت` | `trainer.trainer.Trainer.profile_fit` | دالة |
| `ترينير_ترينير_ترينير_بريبار_اكسيليرات_لودير` | `trainer.trainer.Trainer.prepare_accelerate_loader` | دالة |
| `ترينير_ترينير_ترينير_ترين_ستيب` | `trainer.trainer.Trainer.train_step` | دالة |
| `ترينير_ترينير_ترينير_ترين_يبوتش` | `trainer.trainer.Trainer.train_epoch` | دالة |
| `ترينير_ترينير_ترينير_تيست_شغّل` | `trainer.trainer.Trainer.test_run` | دالة |
| `ترينير_ترينير_ترينير_جلب_ترين_داتالودير` | `trainer.trainer.Trainer.get_train_dataloader` | دالة |
| `ترينير_ترينير_ترينير_جلب_ستشيدولير` | `trainer.trainer.Trainer.get_scheduler` | دالة |
| `ترينير_ترينير_ترينير_جلب_كريتيريون` | `trainer.trainer.Trainer.get_criterion` | دالة |
| `ترينير_ترينير_ترينير_جلب_لر` | `trainer.trainer.Trainer.get_lr` | دالة |
| `ترينير_ترينير_ترينير_جلب_وبتيميزير` | `trainer.trainer.Trainer.get_optimizer` | دالة |
| `ترينير_ترينير_ترينير_جلب_يفال_داتالودير` | `trainer.trainer.Trainer.get_eval_dataloader` | دالة |
| `ترينير_ترينير_ترينير_حدّث_ترينينج_داشبورد_لوجير` | `trainer.trainer.Trainer.update_training_dashboard_logger` | دالة |
| `ترينير_ترينير_ترينير_ديتاتش_لوس_قاموس` | `trainer.trainer.Trainer.detach_loss_dict` | دالة |
| `ترينير_ترينير_ترينير_ريستور_موديل` | `trainer.trainer.Trainer.restore_model` | دالة |
| `ترينير_ترينير_ترينير_ريسيت_لر` | `trainer.trainer.Trainer.reset_lr` | دالة |
| `ترينير_ترينير_ترينير_ساف_بيست_موديل` | `trainer.trainer.Trainer.save_best_model` | دالة |
| `ترينير_ترينير_ترينير_ساف_ترينينج_سكريبت` | `trainer.trainer.Trainer.save_training_script` | دالة |
| `ترينير_ترينير_ترينير_ساف_تشيكبوينت` | `trainer.trainer.Trainer.save_checkpoint` | دالة |
| `ترينير_ترينير_ترينير_سيتوب_اكسيليرات` | `trainer.trainer.Trainer.setup_accelerate` | دالة |
| `ترينير_ترينير_ترينير_سيتوب_ترينينج_ينفيرونمينت` | `trainer.trainer.Trainer.setup_training_environment` | دالة |
| `ترينير_ترينير_ترينير_سيتوب_سمال_شغّل` | `trainer.trainer.Trainer.setup_small_run` | دالة |
| `ترينير_ترينير_ترينير_فورمات_باتش` | `trainer.trainer.Trainer.format_batch` | دالة |
| `ترينير_ترينير_ترينير_فيت` | `trainer.trainer.Trainer.fit` | دالة |
| `ترينير_ترينير_ترينير_فيت_ويث_لارجيست_باتش_حجم` | `trainer.trainer.Trainer.fit_with_largest_batch_size` | دالة |
| `ترينير_ترينير_ترينير_ماستير_بارامس` | `trainer.trainer.Trainer.master_params` | دالة |
| `ترينير_ترينير_ترينير_وبتيميز` | `trainer.trainer.Trainer.optimize` | دالة |
| `ترينير_ترينير_ترينير_يفال_ستيب` | `trainer.trainer.Trainer.eval_step` | دالة |
| `ترينير_ترينير_ترينير_يفال_يبوتش` | `trainer.trainer.Trainer.eval_epoch` | دالة |
| `ترينير_ترينير_ترينير_ينيت_اكسيليرات` | `trainer.trainer.Trainer.init_accelerate` | دالة |
| `ترينير_ترينير_ترينير_ينيت_ترينينج` | `trainer.trainer.Trainer.init_training` | دالة |
| `ترينير_ترينير_ترينير_ينيت_لوجيرس` | `trainer.trainer.Trainer.init_loggers` | دالة |
| `ترينير_ترينير_جلب_جراد_سكالير` | `trainer.trainer.get_grad_scaler` | دالة |
| `ترينير_ترينير_وتيلس_برينت_ترينينج_ينف` | `trainer.trainer_utils.print_training_env` | دالة |
| `ترينير_ترينير_وتيلس_جلب_ستشيدولير` | `trainer.trainer_utils.get_scheduler` | دالة |
| `ترينير_ترينير_وتيلس_جلب_وبتيميزير` | `trainer.trainer_utils.get_optimizer` | دالة |
| `ترينير_ترينير_وتيلس_سيتوب_تورتش_ترينينج_ينف` | `trainer.trainer_utils.setup_torch_training_env` | دالة |
| `ترينير_تسجيل_أساس_داش_لوجير_أساس_داشبورد_لوجير` | `trainer.logging.base_dash_logger.BaseDashboardLogger` | دالة |
| `ترينير_تسجيل_أساس_داش_لوجير_أساس_داشبورد_لوجير_أضف_إعداد` | `trainer.logging.base_dash_logger.BaseDashboardLogger.add_config` | دالة |
| `ترينير_تسجيل_أساس_داش_لوجير_أساس_داشبورد_لوجير_أضف_ارتيفاكت` | `trainer.logging.base_dash_logger.BaseDashboardLogger.add_artifact` | دالة |
| `ترينير_تسجيل_أساس_داش_لوجير_أساس_داشبورد_لوجير_أضف_اوديو` | `trainer.logging.base_dash_logger.BaseDashboardLogger.add_audio` | دالة |
| `ترينير_تسجيل_أساس_داش_لوجير_أساس_داشبورد_لوجير_أضف_اوديوس` | `trainer.logging.base_dash_logger.BaseDashboardLogger.add_audios` | دالة |
| `ترينير_تسجيل_أساس_داش_لوجير_أساس_داشبورد_لوجير_أضف_سكالار` | `trainer.logging.base_dash_logger.BaseDashboardLogger.add_scalar` | دالة |
| `ترينير_تسجيل_أساس_داش_لوجير_أساس_داشبورد_لوجير_أضف_سكالارس` | `trainer.logging.base_dash_logger.BaseDashboardLogger.add_scalars` | دالة |
| `ترينير_تسجيل_أساس_داش_لوجير_أساس_داشبورد_لوجير_أضف_فيجور` | `trainer.logging.base_dash_logger.BaseDashboardLogger.add_figure` | دالة |
| `ترينير_تسجيل_أساس_داش_لوجير_أساس_داشبورد_لوجير_أضف_فيجوريس` | `trainer.logging.base_dash_logger.BaseDashboardLogger.add_figures` | دالة |
| `ترينير_تسجيل_أساس_داش_لوجير_أساس_داشبورد_لوجير_أضف_نص` | `trainer.logging.base_dash_logger.BaseDashboardLogger.add_text` | دالة |
| `ترينير_تسجيل_أساس_داش_لوجير_أساس_داشبورد_لوجير_أضف_هيستوجرام` | `trainer.logging.base_dash_logger.BaseDashboardLogger.add_histogram` | دالة |
| `ترينير_تسجيل_أساس_داش_لوجير_أساس_داشبورد_لوجير_ترين_اوديوس` | `trainer.logging.base_dash_logger.BaseDashboardLogger.train_audios` | دالة |
| `ترينير_تسجيل_أساس_داش_لوجير_أساس_داشبورد_لوجير_ترين_ستيب_إحصاءات` | `trainer.logging.base_dash_logger.BaseDashboardLogger.train_step_stats` | دالة |
| `ترينير_تسجيل_أساس_داش_لوجير_أساس_داشبورد_لوجير_ترين_فيجوريس` | `trainer.logging.base_dash_logger.BaseDashboardLogger.train_figures` | دالة |
| `ترينير_تسجيل_أساس_داش_لوجير_أساس_داشبورد_لوجير_ترين_يبوتش_إحصاءات` | `trainer.logging.base_dash_logger.BaseDashboardLogger.train_epoch_stats` | دالة |
| `ترينير_تسجيل_أساس_داش_لوجير_أساس_داشبورد_لوجير_تيست_اوديوس` | `trainer.logging.base_dash_logger.BaseDashboardLogger.test_audios` | دالة |
| `ترينير_تسجيل_أساس_داش_لوجير_أساس_داشبورد_لوجير_تيست_فيجوريس` | `trainer.logging.base_dash_logger.BaseDashboardLogger.test_figures` | دالة |
| `ترينير_تسجيل_أساس_داش_لوجير_أساس_داشبورد_لوجير_فلوش` | `trainer.logging.base_dash_logger.BaseDashboardLogger.flush` | دالة |
| `ترينير_تسجيل_أساس_داش_لوجير_أساس_داشبورد_لوجير_فينيش` | `trainer.logging.base_dash_logger.BaseDashboardLogger.finish` | دالة |
| `ترينير_تسجيل_أساس_داش_لوجير_أساس_داشبورد_لوجير_موديل_ويغتس` | `trainer.logging.base_dash_logger.BaseDashboardLogger.model_weights` | دالة |
| `ترينير_تسجيل_أساس_داش_لوجير_أساس_داشبورد_لوجير_يفال_إحصاءات` | `trainer.logging.base_dash_logger.BaseDashboardLogger.eval_stats` | دالة |
| `ترينير_تسجيل_أساس_داش_لوجير_أساس_داشبورد_لوجير_يفال_اوديوس` | `trainer.logging.base_dash_logger.BaseDashboardLogger.eval_audios` | دالة |
| `ترينير_تسجيل_أساس_داش_لوجير_أساس_داشبورد_لوجير_يفال_فيجوريس` | `trainer.logging.base_dash_logger.BaseDashboardLogger.eval_figures` | دالة |
| `ترينير_تسجيل_تينسوربورد_لوجير_تينسوربورد_لوجير` | `trainer.logging.tensorboard_logger.TensorboardLogger` | دالة |
| `ترينير_تسجيل_تينسوربورد_لوجير_تينسوربورد_لوجير_أضف_ارتيفاكت` | `trainer.logging.tensorboard_logger.TensorboardLogger.add_artifact` | دالة |
| `ترينير_تسجيل_تينسوربورد_لوجير_تينسوربورد_لوجير_أضف_اوديو` | `trainer.logging.tensorboard_logger.TensorboardLogger.add_audio` | دالة |
| `ترينير_تسجيل_تينسوربورد_لوجير_تينسوربورد_لوجير_أضف_سكالار` | `trainer.logging.tensorboard_logger.TensorboardLogger.add_scalar` | دالة |
| `ترينير_تسجيل_تينسوربورد_لوجير_تينسوربورد_لوجير_أضف_فيجور` | `trainer.logging.tensorboard_logger.TensorboardLogger.add_figure` | دالة |
| `ترينير_تسجيل_تينسوربورد_لوجير_تينسوربورد_لوجير_أضف_نص` | `trainer.logging.tensorboard_logger.TensorboardLogger.add_text` | دالة |
| `ترينير_تسجيل_تينسوربورد_لوجير_تينسوربورد_لوجير_أضف_هيستوجرام` | `trainer.logging.tensorboard_logger.TensorboardLogger.add_histogram` | دالة |
| `ترينير_تسجيل_تينسوربورد_لوجير_تينسوربورد_لوجير_فلوش` | `trainer.logging.tensorboard_logger.TensorboardLogger.flush` | دالة |
| `ترينير_تسجيل_تينسوربورد_لوجير_تينسوربورد_لوجير_فينيش` | `trainer.logging.tensorboard_logger.TensorboardLogger.finish` | دالة |
| `ترينير_تسجيل_دومي_لوجير_دومي_لوجير` | `trainer.logging.dummy_logger.DummyLogger` | دالة |
| `ترينير_تسجيل_دومي_لوجير_دومي_لوجير_أضف_إعداد` | `trainer.logging.dummy_logger.DummyLogger.add_config` | دالة |
| `ترينير_تسجيل_دومي_لوجير_دومي_لوجير_أضف_ارتيفاكت` | `trainer.logging.dummy_logger.DummyLogger.add_artifact` | دالة |
| `ترينير_تسجيل_دومي_لوجير_دومي_لوجير_أضف_اوديو` | `trainer.logging.dummy_logger.DummyLogger.add_audio` | دالة |
| `ترينير_تسجيل_دومي_لوجير_دومي_لوجير_أضف_سكالار` | `trainer.logging.dummy_logger.DummyLogger.add_scalar` | دالة |
| `ترينير_تسجيل_دومي_لوجير_دومي_لوجير_أضف_فيجور` | `trainer.logging.dummy_logger.DummyLogger.add_figure` | دالة |
| `ترينير_تسجيل_دومي_لوجير_دومي_لوجير_أضف_نص` | `trainer.logging.dummy_logger.DummyLogger.add_text` | دالة |
| `ترينير_تسجيل_دومي_لوجير_دومي_لوجير_فلوش` | `trainer.logging.dummy_logger.DummyLogger.flush` | دالة |
| `ترينير_تسجيل_دومي_لوجير_دومي_لوجير_فينيش` | `trainer.logging.dummy_logger.DummyLogger.finish` | دالة |
| `ترينير_تسجيل_دومي_لوجير_دومي_لوجير_موديل_ويغتس` | `trainer.logging.dummy_logger.DummyLogger.model_weights` | دالة |
| `ترينير_تسجيل_فاكتوري_لوجير_فاكتوري` | `trainer.logging.factory.logger_factory` | دالة |
| `ترينير_تسجيل_كونسول_لوجير_تكولورس` | `trainer.logging.console_logger.tcolors` | دالة |
| `ترينير_تسجيل_كونسول_لوجير_كونسول_لوجير` | `trainer.logging.console_logger.ConsoleLogger` | دالة |
| `ترينير_تسجيل_كونسول_لوجير_كونسول_لوجير_برينت_ترين_بدء` | `trainer.logging.console_logger.ConsoleLogger.print_train_start` | دالة |
| `ترينير_تسجيل_كونسول_لوجير_كونسول_لوجير_برينت_ترين_ستيب` | `trainer.logging.console_logger.ConsoleLogger.print_train_step` | دالة |
| `ترينير_تسجيل_كونسول_لوجير_كونسول_لوجير_برينت_ترين_يبوتش_نهاية` | `trainer.logging.console_logger.ConsoleLogger.print_train_epoch_end` | دالة |
| `ترينير_تسجيل_كونسول_لوجير_كونسول_لوجير_برينت_يبوتش_بدء` | `trainer.logging.console_logger.ConsoleLogger.print_epoch_start` | دالة |
| `ترينير_تسجيل_كونسول_لوجير_كونسول_لوجير_برينت_يبوتش_نهاية` | `trainer.logging.console_logger.ConsoleLogger.print_epoch_end` | دالة |
| `ترينير_تسجيل_كونسول_لوجير_كونسول_لوجير_برينت_يفال_بدء` | `trainer.logging.console_logger.ConsoleLogger.print_eval_start` | دالة |
| `ترينير_تسجيل_كونسول_لوجير_كونسول_لوجير_برينت_يفال_ستيب` | `trainer.logging.console_logger.ConsoleLogger.print_eval_step` | دالة |
| `ترينير_تسجيل_كونسول_لوجير_كونسول_لوجير_جلب_وقت` | `trainer.logging.console_logger.ConsoleLogger.get_time` | دالة |
| `ترينير_تسجيل_كونسول_لوجير_كونسول_لوجير_سجل_ويث_فلوش` | `trainer.logging.console_logger.ConsoleLogger.log_with_flush` | دالة |
| `ترينير_تسجيل_واندب_لوجير_واندب_لوجير` | `trainer.logging.wandb_logger.WandbLogger` | دالة |
| `ترينير_تسجيل_واندب_لوجير_واندب_لوجير_أضف_ارتيفاكت` | `trainer.logging.wandb_logger.WandbLogger.add_artifact` | دالة |
| `ترينير_تسجيل_واندب_لوجير_واندب_لوجير_أضف_اوديو` | `trainer.logging.wandb_logger.WandbLogger.add_audio` | دالة |
| `ترينير_تسجيل_واندب_لوجير_واندب_لوجير_أضف_سكالار` | `trainer.logging.wandb_logger.WandbLogger.add_scalar` | دالة |
| `ترينير_تسجيل_واندب_لوجير_واندب_لوجير_أضف_فيجور` | `trainer.logging.wandb_logger.WandbLogger.add_figure` | دالة |
| `ترينير_تسجيل_واندب_لوجير_واندب_لوجير_أضف_نص` | `trainer.logging.wandb_logger.WandbLogger.add_text` | دالة |
| `ترينير_تسجيل_واندب_لوجير_واندب_لوجير_أضف_هيستوجرام` | `trainer.logging.wandb_logger.WandbLogger.add_histogram` | دالة |
| `ترينير_تسجيل_واندب_لوجير_واندب_لوجير_فلوش` | `trainer.logging.wandb_logger.WandbLogger.flush` | دالة |
| `ترينير_تسجيل_واندب_لوجير_واندب_لوجير_فينيش` | `trainer.logging.wandb_logger.WandbLogger.finish` | دالة |
| `ترينير_تورتش_ديستريبوتيد_سامبلير_غلاف` | `trainer.torch.DistributedSamplerWrapper` | دالة |
| `ترينير_تورتش_ديستريبوتيد_سامبلير_غلاف_حالة_قاموس` | `trainer.torch.DistributedSamplerWrapper.state_dict` | دالة |
| `ترينير_تورتش_ديستريبوتيد_سامبلير_غلاف_حمّل_حالة_قاموس` | `trainer.torch.DistributedSamplerWrapper.load_state_dict` | دالة |
| `ترينير_تورتش_ديستريبوتيد_سامبلير_غلاف_ضبط_يبوتش` | `trainer.torch.DistributedSamplerWrapper.set_epoch` | دالة |
| `ترينير_تورتش_ستيبويس_جرادوال_LR` | `trainer.torch.StepwiseGradualLR` | دالة |
| `ترينير_تورتش_ستيبويس_جرادوال_LR_جلب_لر` | `trainer.torch.StepwiseGradualLR.get_lr` | دالة |
| `ترينير_تورتش_نوم_LR` | `trainer.torch.NoamLR` | دالة |
| `ترينير_تورتش_نوم_LR_جلب_لر` | `trainer.torch.NoamLR.get_lr` | دالة |
| `ترينير_جينيريك_وتيلس_إلى_ديفيك` | `trainer.generic_utils.to_device` | دالة |
| `ترينير_جينيريك_وتيلس_احذف_يكسبيريمينت_فولدير` | `trainer.generic_utils.remove_experiment_folder` | دالة |
| `ترينير_جينيريك_وتيلس_جلب_جيت_برانتش` | `trainer.generic_utils.get_git_branch` | دالة |
| `ترينير_جينيريك_وتيلس_جلب_ديفيك` | `trainer.generic_utils.get_device` | دالة |
| `ترينير_جينيريك_وتيلس_جلب_كوميت_هاش` | `trainer.generic_utils.get_commit_hash` | دالة |
| `ترينير_جينيريك_وتيلس_جلب_يكسبيريمينت_فولدير_مسار` | `trainer.generic_utils.get_experiment_folder_path` | دالة |
| `ترينير_جينيريك_وتيلس_ضبط_بارتيال_حالة_قاموس` | `trainer.generic_utils.set_partial_state_dict` | دالة |
| `ترينير_جينيريك_وتيلس_عدد_باراميتيرس` | `trainer.generic_utils.count_parameters` | دالة |
| `ترينير_جينيريك_وتيلس_كيب_متوسط` | `trainer.generic_utils.KeepAverage` | دالة |
| `ترينير_جينيريك_وتيلس_كيب_متوسط_أضف_قيم` | `trainer.generic_utils.KeepAverage.add_values` | دالة |
| `ترينير_جينيريك_وتيلس_كيب_متوسط_أضف_قيمة` | `trainer.generic_utils.KeepAverage.add_value` | دالة |
| `ترينير_جينيريك_وتيلس_كيب_متوسط_حدّث_قيم` | `trainer.generic_utils.KeepAverage.update_values` | دالة |
| `ترينير_جينيريك_وتيلس_كيب_متوسط_حدّث_قيمة` | `trainer.generic_utils.KeepAverage.update_value` | دالة |
| `ترينير_جينيريك_وتيلس_كيب_متوسط_عناصر` | `trainer.generic_utils.KeepAverage.items` | دالة |
| `ترينير_جينيريك_وتيلس_هل_اوتوكاست_افيلابل` | `trainer.generic_utils.is_autocast_available` | دالة |
| `ترينير_جينيريك_وتيلس_هل_بيتورتش_عند_ليست_2_3` | `trainer.generic_utils.is_pytorch_at_least_2_3` | دالة |
| `ترينير_جينيريك_وتيلس_هل_بيتورتش_عند_ليست_2_4` | `trainer.generic_utils.is_pytorch_at_least_2_4` | دالة |
| `ترينير_جينيريك_وتيلس_يمبتي_ذاكرة_مؤقتة` | `trainer.generic_utils.empty_cache` | دالة |
| `ترينير_ديستريبوت_جلب_جبوس` | `trainer.distribute.get_gpus` | دالة |
| `ترينير_ديستريبوت_ديستريبوت` | `trainer.distribute.distribute` | دالة |
| `ترينير_كالباكس_ترينير_رد_نداء` | `trainer.callbacks.TrainerCallback` | دالة |
| `ترينير_كالباكس_ترينير_رد_نداء_بارس_كالباكس_قاموس` | `trainer.callbacks.TrainerCallback.parse_callbacks_dict` | دالة |
| `ترينير_كالباكس_ترينير_رد_نداء_عند_ترين_ستيب_بدء` | `trainer.callbacks.TrainerCallback.on_train_step_start` | دالة |
| `ترينير_كالباكس_ترينير_رد_نداء_عند_ترين_ستيب_نهاية` | `trainer.callbacks.TrainerCallback.on_train_step_end` | دالة |
| `ترينير_كالباكس_ترينير_رد_نداء_عند_ترين_يبوتش_بدء` | `trainer.callbacks.TrainerCallback.on_train_epoch_start` | دالة |
| `ترينير_كالباكس_ترينير_رد_نداء_عند_ترين_يبوتش_نهاية` | `trainer.callbacks.TrainerCallback.on_train_epoch_end` | دالة |
| `ترينير_كالباكس_ترينير_رد_نداء_عند_كيبورد_ينتيروبت` | `trainer.callbacks.TrainerCallback.on_keyboard_interrupt` | دالة |
| `ترينير_كالباكس_ترينير_رد_نداء_عند_يبوتش_بدء` | `trainer.callbacks.TrainerCallback.on_epoch_start` | دالة |
| `ترينير_كالباكس_ترينير_رد_نداء_عند_يبوتش_نهاية` | `trainer.callbacks.TrainerCallback.on_epoch_end` | دالة |
| `ترينير_كالباكس_ترينير_رد_نداء_عند_ينيت_بدء` | `trainer.callbacks.TrainerCallback.on_init_start` | دالة |
| `ترينير_كالباكس_ترينير_رد_نداء_عند_ينيت_نهاية` | `trainer.callbacks.TrainerCallback.on_init_end` | دالة |
| `ترينير_كالباكس_ترينير_رد_نداء_قبل_باكوارد_باس` | `trainer.callbacks.TrainerCallback.before_backward_pass` | دالة |
| `ترينير_كالباكس_ترينير_رد_نداء_قبل_جرادينت_كليبينج` | `trainer.callbacks.TrainerCallback.before_gradient_clipping` | دالة |
| `ترينير_موديل_ترينير_موديل` | `trainer.model.TrainerModel` | دالة |
| `ترينير_موديل_ترينير_موديل_ترين_ستيب` | `trainer.model.TrainerModel.train_step` | دالة |
| `ترينير_موديل_ترينير_موديل_ترين_سجل` | `trainer.model.TrainerModel.train_log` | دالة |
| `ترينير_موديل_ترينير_موديل_تيست_سجل` | `trainer.model.TrainerModel.test_log` | دالة |
| `ترينير_موديل_ترينير_موديل_تيست_شغّل` | `trainer.model.TrainerModel.test_run` | دالة |
| `ترينير_موديل_ترينير_موديل_جلب_بيانات_لودير` | `trainer.model.TrainerModel.get_data_loader` | دالة |
| `ترينير_موديل_ترينير_موديل_جلب_ستشيدولير` | `trainer.model.TrainerModel.get_scheduler` | دالة |
| `ترينير_موديل_ترينير_موديل_جلب_كريتيريون` | `trainer.model.TrainerModel.get_criterion` | دالة |
| `ترينير_موديل_ترينير_موديل_جلب_لر` | `trainer.model.TrainerModel.get_lr` | دالة |
| `ترينير_موديل_ترينير_موديل_جلب_وبتيميزير` | `trainer.model.TrainerModel.get_optimizer` | دالة |
| `ترينير_موديل_ترينير_موديل_سكاليد_باكوارد` | `trainer.model.TrainerModel.scaled_backward` | دالة |
| `ترينير_موديل_ترينير_موديل_عند_ترين_ستيب_بدء` | `trainer.model.TrainerModel.on_train_step_start` | دالة |
| `ترينير_موديل_ترينير_موديل_عند_ترين_ستيب_نهاية` | `trainer.model.TrainerModel.on_train_step_end` | دالة |
| `ترينير_موديل_ترينير_موديل_عند_ترين_يبوتش_بدء` | `trainer.model.TrainerModel.on_train_epoch_start` | دالة |
| `ترينير_موديل_ترينير_موديل_عند_ترين_يبوتش_نهاية` | `trainer.model.TrainerModel.on_train_epoch_end` | دالة |
| `ترينير_موديل_ترينير_موديل_عند_كيبورد_ينتيروبت` | `trainer.model.TrainerModel.on_keyboard_interrupt` | دالة |
| `ترينير_موديل_ترينير_موديل_عند_يبوتش_بدء` | `trainer.model.TrainerModel.on_epoch_start` | دالة |
| `ترينير_موديل_ترينير_موديل_عند_يبوتش_نهاية` | `trainer.model.TrainerModel.on_epoch_end` | دالة |
| `ترينير_موديل_ترينير_موديل_عند_ينيت_بدء` | `trainer.model.TrainerModel.on_init_start` | دالة |
| `ترينير_موديل_ترينير_موديل_عند_ينيت_نهاية` | `trainer.model.TrainerModel.on_init_end` | دالة |
| `ترينير_موديل_ترينير_موديل_فورمات_باتش` | `trainer.model.TrainerModel.format_batch` | دالة |
| `ترينير_موديل_ترينير_موديل_فورمات_باتش_عند_ديفيك` | `trainer.model.TrainerModel.format_batch_on_device` | دالة |
| `ترينير_موديل_ترينير_موديل_فوروارد` | `trainer.model.TrainerModel.forward` | دالة |
| `ترينير_موديل_ترينير_موديل_قبل_باكوارد_باس` | `trainer.model.TrainerModel.before_backward_pass` | دالة |
| `ترينير_موديل_ترينير_موديل_قبل_جرادينت_كليبينج` | `trainer.model.TrainerModel.before_gradient_clipping` | دالة |
| `ترينير_موديل_ترينير_موديل_وبتيميز` | `trainer.model.TrainerModel.optimize` | دالة |
| `ترينير_موديل_ترينير_موديل_يفال_ستيب` | `trainer.model.TrainerModel.eval_step` | دالة |
| `ترينير_موديل_ترينير_موديل_يفال_سجل` | `trainer.model.TrainerModel.eval_log` | دالة |
| `ترينير_وتيلس_ديستريبوتيد_جلب_رانك` | `trainer.utils.distributed.get_rank` | دالة |
| `ترينير_وتيلس_ديستريبوتيد_رانك_زيرو_برينت` | `trainer.utils.distributed.rank_zero_print` | دالة |
| `ترينير_وتيلس_ديستريبوتيد_رانك_زيرو_فقط` | `trainer.utils.distributed.rank_zero_only` | دالة |
| `ترينير_وتيلس_ديستريبوتيد_رانك_زيرو_لوجير_معلومات` | `trainer.utils.distributed.rank_zero_logger_info` | دالة |
| `ترينير_وتيلس_ديستريبوتيد_ريدوك_تينسور` | `trainer.utils.distributed.reduce_tensor` | دالة |
| `ترينير_وتيلس_ديستريبوتيد_هل_ديست_افيل_اند_ينيتياليزيد` | `trainer.utils.distributed.is_dist_avail_and_initialized` | دالة |
| `ترينير_وتيلس_ديستريبوتيد_هل_مين_بروسيس` | `trainer.utils.distributed.is_main_process` | دالة |
| `ترينير_وتيلس_ديستريبوتيد_ينيت_ديستريبوتيد` | `trainer.utils.distributed.init_distributed` | دالة |
| `ترينير_وتيلس_كبو_ميموري_جلب_افيلابل_كبو_ميموري` | `trainer.utils.cpu_memory.get_available_cpu_memory` | دالة |
| `ترينير_وتيلس_كبو_ميموري_ضبط_كبو_ميموري_حد` | `trainer.utils.cpu_memory.set_cpu_memory_limit` | دالة |
| `ترينير_وتيلس_كبو_ميموري_هل_اوت_من_كبو_ميموري` | `trainer.utils.cpu_memory.is_out_of_cpu_memory` | دالة |
| `ترينير_وتيلس_كودا_ميموري_جك_كودا` | `trainer.utils.cuda_memory.gc_cuda` | دالة |
| `ترينير_وتيلس_كودا_ميموري_جلب_كودا_إجمالي_ميموري` | `trainer.utils.cuda_memory.get_cuda_total_memory` | دالة |
| `ترينير_وتيلس_كودا_ميموري_جلب_كودا_اسوميد_افيلابل_ميموري` | `trainer.utils.cuda_memory.get_cuda_assumed_available_memory` | دالة |
| `ترينير_وتيلس_كودا_ميموري_جلب_كودا_افيلابل_ميموري` | `trainer.utils.cuda_memory.get_cuda_available_memory` | دالة |
| `ترينير_وتيلس_كودا_ميموري_جلب_كودا_بلوكيد_ميموري` | `trainer.utils.cuda_memory.get_cuda_blocked_memory` | دالة |
| `ترينير_وتيلس_كودا_ميموري_شاولد_ريدوك_باتش_حجم` | `trainer.utils.cuda_memory.should_reduce_batch_size` | دالة |
| `ترينير_وتيلس_كودا_ميموري_كودا_ميمينفو` | `trainer.utils.cuda_memory.cuda_meminfo` | دالة |
| `ترينير_وتيلس_كودا_ميموري_هل_كودا_اوت_من_ميموري` | `trainer.utils.cuda_memory.is_cuda_out_of_memory` | دالة |
| `ترينير_وتيلس_كودا_ميموري_هل_كودن_سنافو` | `trainer.utils.cuda_memory.is_cudnn_snafu` | دالة |
| `ترينير_يو_انسخ_موديل_فيليس` | `trainer.io.copy_model_files` | دالة |
| `ترينير_يو_جلب_آخر_تشيكبوينت` | `trainer.io.get_last_checkpoint` | دالة |
| `ترينير_يو_جلب_وسير_بيانات_دير` | `trainer.io.get_user_data_dir` | دالة |
| `ترينير_يو_حمّل_فسبيك` | `trainer.io.load_fsspec` | دالة |
| `ترينير_يو_رتّب_تشيكبوينتس` | `trainer.io.sort_checkpoints` | دالة |
| `ترينير_يو_ساف_بيست_موديل` | `trainer.io.save_best_model` | دالة |
| `ترينير_يو_ساف_تشيكبوينت` | `trainer.io.save_checkpoint` | دالة |
| `ترينير_يو_ساف_فسبيك` | `trainer.io.save_fsspec` | دالة |
| `ترينير_يو_ساف_موديل` | `trainer.io.save_model` | دالة |
| `ترينير_يو_كيب_ن_تشيكبوينتس` | `trainer.io.keep_n_checkpoints` | دالة |
| `ترينير_تسجيل_أساس_داش_لوجير_TYPE_تشيكينج` | `trainer.logging.base_dash_logger.TYPE_CHECKING` | ثابت |
| `ترينير_تسجيل_دومي_لوجير_TYPE_تشيكينج` | `trainer.logging.dummy_logger.TYPE_CHECKING` | ثابت |
| `ترينير_تسجيل_كونسول_لوجير_تكولورس_BOLD` | `trainer.logging.console_logger.tcolors.BOLD` | ثابت |
| `ترينير_تسجيل_كونسول_لوجير_تكولورس_ENDC` | `trainer.logging.console_logger.tcolors.ENDC` | ثابت |
| `ترينير_تسجيل_كونسول_لوجير_تكولورس_FAIL` | `trainer.logging.console_logger.tcolors.FAIL` | ثابت |
| `ترينير_تسجيل_كونسول_لوجير_تكولورس_هيدير` | `trainer.logging.console_logger.tcolors.HEADER` | ثابت |
| `ترينير_تسجيل_كونسول_لوجير_تكولورس_وارنينج` | `trainer.logging.console_logger.tcolors.WARNING` | ثابت |
| `ترينير_تسجيل_كونسول_لوجير_تكولورس_وكبلوي` | `trainer.logging.console_logger.tcolors.OKBLUE` | ثابت |
| `ترينير_تسجيل_كونسول_لوجير_تكولورس_وكجرين` | `trainer.logging.console_logger.tcolors.OKGREEN` | ثابت |
| `ترينير_تسجيل_كونسول_لوجير_تكولورس_ونديرلين` | `trainer.logging.console_logger.tcolors.UNDERLINE` | ثابت |
| `ترينير_كالباكس_TYPE_تشيكينج` | `trainer.callbacks.TYPE_CHECKING` | ثابت |
| `ترينير_موديل_TYPE_تشيكينج` | `trainer.model.TYPE_CHECKING` | ثابت |
